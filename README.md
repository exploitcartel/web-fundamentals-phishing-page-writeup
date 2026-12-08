<div align="center">

# 🌐 HOW A PHISHING PAGE WORKS

### Lab notebook: HTML, CSS, DNS, HTTP and the form that steals a password

![type](https://img.shields.io/badge/type-lab%20notebook-f72585?style=flat-square&labelColor=1b1b1b)
![level](https://img.shields.io/badge/level-beginner-f72585?style=flat-square&labelColor=1b1b1b)
![topics](https://img.shields.io/badge/topics-HTML%20%7C%20CSS%20%7C%20DNS%20%7C%20HTTP-f72585?style=flat-square&labelColor=1b1b1b)
![answers](https://img.shields.io/badge/answers-6%2F6-f72585?style=flat-square&labelColor=1b1b1b)

</div>

---

> **Scope.** An introductory web-fundamentals lab built around the phishing site from the previous investigation, `tbfc-holiday-2026.thm/confirm`. Nothing is attacked. The lab shows how a browser renders a page and talks to a server, using the phishing portal itself as the worked example: what the **victim** saw, what the **developer** wrote, and what an **analyst** watching the network would see.

## 📓 Notebook index

1. [The three pillars of a web page](#1-the-three-pillars-of-a-web-page)
2. [From a domain name to a page: DNS, HTTP, status codes, methods, headers](#2-from-a-domain-name-to-a-page)
3. [The same page through three lenses](#3-the-same-page-through-three-lenses)
   - [Lens 1: the victim](#lens-1-the-victim-the-site)
   - [Lens 2: the developer](#lens-2-the-developer-the-code)
   - [Lens 3: the analyst](#lens-3-the-analyst-the-request)
4. [Questions and answers](#4-questions-and-answers)
5. [Indicators](#5-indicators)
6. [MITRE ATT&CK mapping](#6-mitre-attck-mapping)
7. [Key takeaways](#7-key-takeaways)

---

## 1. The three pillars of a web page

Every web page a browser renders is built from three layers.

| Layer | Role | How it looks | Example |
|-------|------|--------------|---------|
| **HTML** (HyperText Markup Language) | **Structure**: text blocks, buttons, images | Tags such as `<h1>`, `<p>`, `<img>` that tell the browser what each piece is and how it fits together | `<h1>Title</h1>` |
| **CSS** (Cascading Style Sheets) | **Appearance**: colours, fonts, sizes, alignment, backgrounds | Rules instead of tags | `h1 { color: red; }` makes every heading red |
| **JavaScript** | **Behaviour**: animations, pop-ups, interactivity | Code run by the browser | A static phishing form does not strictly need it, but any modern interactive site depends on it |

## 2. From a domain name to a page

On top of structure and style sits the network layer that gets the page to the browser in the first place:

1. The browser resolves the domain name (`tbfc-holiday-2026.thm`) to an IP address through **DNS**.
2. The browser connects to that IP and sends an **HTTP** request for the page.
3. The server responds with a **status code** (`200 OK`, `404 Not Found`, ...) plus the page content.

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS resolver
    participant S as Web server (10.10.87.42)
    B->>D: what is the address for tbfc-holiday-2026.thm?
    D-->>B: 10.10.87.42
    B->>S: GET /confirm HTTP/1.1
    S-->>B: HTTP/1.1 200 OK + HTML page
    Note over B,S: later, on "Claim My Gift"
    B->>S: POST /submit (form data, including the password)
```

**Methods.** An HTTP request carries a method that tells the server what the browser wants to do:

| Method | Meaning |
|--------|---------|
| `GET` | Simply load a page |
| `POST` | Submit data (a login, a form) |
| `DELETE` | Remove something |

**Headers.** Requests and responses also carry headers, metadata lines such as `User-Agent` (identifies the browser and OS making the request) or `Content-Type` (tells the browser what kind of data is in the response body).

---

## 3. The same page through three lenses

The lab's interactive demo splits the same phishing page into three tabs: what the victim sees, what the developer sees (source code), and what an analyst watching network traffic sees.

![Intro screen of the demo](images/01-web-fundamentals-intro.png)

### Lens 1: the victim ("The Site")

This is the rendered "TBFC Holiday Gift Portal" form, the page an employee would see after clicking the phishing link. The address bar shows `https://tbfc-holiday-2026.thm/confirm`. It asks for:

- a full name (pre-filled with `Sarah`)
- department or team
- the systems and applications used daily
- notably, **a current system password** (highlighted in red in the demo)
- the security tools the team uses

and ends with a footer line, "Our IT team uses this to ensure your systems stay correctly configured during your time off", and a **Claim My Gift** button. It is styled to look like a legitimate internal HR tool.

![The site, victim view](images/02-the-site-victim-view.png)

### Lens 2: the developer ("The Code")

The raw HTML and CSS behind that page:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>TBFC Holiday Gift Portal</title>
    <style>
      body   { background: #fdf6e3; font-family: Arial; }
      h1     { color: #1a4731; }
      button { background: #c9a84c; color: #1a4731; }
    </style>
  </head>
  <body>
    <h1>TBFC Holiday Gift Portal</h1>
    <p>Please confirm your details below.</p>
    <form method="POST" action="/submit">
      <label>Full Name</label>
      <input type="text" value="Sarah" />
      <label>Department / Team</label>
      <input type="text" />
      <label>Which systems and applications do you use daily?</label>
      <textarea rows="2"></textarea>
      <label>For account verification, please enter your current system password</label>
      <input type="password" />
      <label>What security tools does your team use?</label>
      <textarea rows="2"></textarea>
      <small>Our IT team uses this to ensure your systems stay correctly configured during your time off.</small>
      <button type="submit">Claim My Gift &rarr;</button>
    </form>
  </body>
</html>
```

The demo annotates exactly which lines make this a credential-harvesting form instead of a real HR portal:

| Line(s) | Code | What it means |
|---------|------|---------------|
| 1 | `<!DOCTYPE html>` | Tells the browser: this is a web page. Without it, browsers guess, and often guess wrong. |
| 6-10 | `<style>` block | CSS controls colours, fonts and layout. This is what makes the page look like a professional HR portal. |
| 17 | `<form method="POST" action="/submit">` | `POST` sends data to the server when the form is submitted. `GET` only fetches a page. |
| 28-29 | `<input type="password" />` | A real HR form never asks for your system password. **This is the field that should have stopped everyone.** |
| 35 | `<button type="submit">` | Clicking "Claim My Gift" triggers the POST request, sending everything in the form to the server. |

![The code, annotated HTML and CSS](images/03-the-code-html-css-annotated.png)

The `<form method="POST" action="/submit">` line is what actually exfiltrates the victim's data the moment "Claim My Gift" is clicked.

### Lens 3: the analyst ("The Request")

The network-level view: DNS resolution followed by the raw HTTP request and response. The demo draws three exchanges before any page loads:

1. **Your browser** asks the **DNS resolver**: "what is the address for `tbfc-holiday-2026.thm`?"
2. The **DNS resolver** replies with the server's IP address: `10.10.87.42`.
3. **Your browser** connects to that IP and requests the page: `https://10.10.87.42`.

![The request, DNS and HTTP exchange](images/04-the-request-dns-http.png)

```
DNS lookup:
  Browser  -> DNS resolver : "what is the address for tbfc-holiday-2026.thm?"
  Resolver -> Browser      : 10.10.87.42

HTTP request (browser -> server):
  GET /confirm HTTP/1.1
  Host: tbfc-holiday-2026.thm
  User-Agent: Mozilla/5.0
  Accept: text/html

HTTP response (server -> browser):
  HTTP/1.1 200 OK
  Content-Type: text/html
  Content-Length: 1842
  Set-Cookie: session=abc123; HttpOnly
  <!DOCTYPE html> ...
```

What each line means (the demo explains the request side line by line):

| Line | Direction | Meaning |
|------|-----------|---------|
| `GET /confirm HTTP/1.1` | request | A request to GET the confirm page |
| `Host: tbfc-holiday-2026.thm` | request | Domain you requested to access |
| `User-Agent: Mozilla/5.0` | request | The identifier of your web browser |
| `Accept: text/html` | request | Formats your browser accepts |
| `HTTP/1.1 200 OK` | response | Server's status code (200 OK) |
| `Content-Type: text/html` | response | The body is an HTML page |
| `Content-Length: 1842` | response | Size of the body in bytes |
| `Set-Cookie: session=abc123; HttpOnly` | response | A session cookie that scripts cannot read (`HttpOnly`) |

The resolved IP (`10.10.87.42`) is the actual server hosting the phishing page: the piece of infrastructure an analyst would **pivot on** to find other domains or victims tied to the same attacker.

---

## 4. Questions and answers

**Part A: How a web page is made**

| Question | Answer |
|----------|--------|
| What language defines the structure of web pages and uses tags like `<p>`? | `HTML` |
| Hex value of the demo page's background colour | `#fdf6e3` (from `body { background: #fdf6e3; }`) |
| What language is used for web page animation and interactivity? | `JavaScript` |

**Part B: The attacker's site**

| Question | Answer |
|----------|--------|
| IP address of the malicious `tbfc-holiday-2026.thm` domain | `10.10.87.42` |
| User-Agent header the browser provided | `Mozilla/5.0` |
| Status code the web server returned | `200` |

## 5. Indicators

| Type | Value |
|------|-------|
| Domain | `tbfc-holiday-2026[.]thm` |
| URL | `https://tbfc-holiday-2026[.]thm/confirm` |
| IP | `10.10.87.42` |
| Form action | `POST /submit` |
| Harvested fields | Full name, department, daily systems, **current system password**, security tools |
| Server cookie | `session=abc123; HttpOnly` |

## 6. MITRE ATT&CK mapping

| Technique | ID | Where |
|-----------|----|-------|
| Phishing: Spearphishing Link | T1566.002 | The `/confirm` page delivered by link |
| Phishing for Information: Spearphishing Link | T1598.003 | A form that collects the password and team details |
| Acquire Infrastructure: Domains | T1583.001 | `tbfc-holiday-2026.thm` |
| Gather Victim Org Information | T1591 | The "security tools" and "systems used daily" questions |

## 7. Key takeaways

- Separating structure (HTML), style (CSS) and behaviour (JavaScript) is what lets a phishing page be cloned convincingly in minutes: the attacker only needs to copy structure and style, and no backend logic is required to make it look legitimate.
- The most telling line in the source is not disguised at all: a plain `<input type="password">` on a form that has no business asking for one. Reading the page source before trusting a form is a practical, low-effort defence.
- DNS resolution happens before any content loads, so the resolved IP of a suspicious domain is one of the first and most durable pieces of infrastructure an analyst can pivot on.
- HTTP status codes and methods are not just plumbing: a `GET` followed by a `POST` to `/submit` is the exact moment data left the victim's browser and reached the attacker.

---

<div align="center">

**exploitcartel ⚡ read the source before you trust the form**

</div>
