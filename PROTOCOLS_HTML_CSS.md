# Web Application Programming

## Unit 1: Introduction

![Bidur Sapkota](https://www.bidursapkota.com.np/images/gravatar.webp "Bidur Sapkota - Developer")&nbsp;[Bidur Sapkota](https://www.bidursapkota.com.np/)

![Web Application Programming Unit One by Bidur Sapkota](/images/unit-1/11-web-application-programming-1.webp "Web Application Programming Unit One – Blog by Bidur Sapkota")

## Table of Contents

1. [1.1 Overview of Web Applications and Evolution of Web Architecture](#11-overview-of-web-applications-and-evolution-of-web-architecture)
2. [1.2 Client-Server Architecture, HTTP, HTTPS, URLs, DNS, and Web Browsers](#12-client-server-architecture-http-https-urls-dns-and-web-browsers)
3. [1.3 Html basics: Syntax, tags, attributes, forms and inputs, tables, lists, multimedia, semantic HTML5 elements](#13-html-basics-syntax-tags-attributes-forms-and-inputs-tables-lists-multimedia-semantic-html5-elements)
4. [1.4 CSS Basics: Selectors, Properties, Values, Box Model](#14-css-basics-selectors-properties-values-box-model)
5. [1.5 CSS Framework: Bootstrap](#15-css-framework-bootstrap)
6. [Tutorial: Flexbox, Grid, Media queries](#tutorial-flexbox-grid-media-queries)
7. [Lab: Portfolio Website](#lab-portfolio-website)

## 1.1 Overview of Web Applications and Evolution of Web Architecture

### The World Wide Web

The World Wide Web (WWW) is an information system that enables documents and resources to be shared over the Internet. It was invented by Tim Berners-Lee in 1989 and operates using the Hypertext Transfer Protocol (HTTP). Users access web resources through web browsers, which render content written in markup languages such as HTML.

The Internet is the global network of interconnected computers, while the Web is one of the services that runs on top of the Internet. Other services include email, FTP, and DNS.

### Web Applications

A web application is a software program that runs on a web server and is accessed by users through a web browser over a network. Unlike desktop applications, web applications do not require installation on the user's device.

Characteristics of web applications include platform independence (accessible from any device with a browser), centralised data storage (data resides on the server), automatic updates (deployed centrally without user action), and network dependency (a functioning connection is generally required).

### Evolution of the Web

_Explain the evolution of web architecture. [3] (2082 Chaitra, Regular - BEI)_

_Explain evolution of web architecture. [2] (2082 Chaitra, Regular - BCT)_

**Web 1.0 (1990s to Early 2000s)** consisted of read-only static HTML pages. Interactivity was minimal and information flow was unidirectional from server to client. Typical examples include early corporate websites and online brochures.

**Web 2.0 (Mid-2000s to 2010s)** introduced user-generated content, rich interfaces powered by AJAX, and two-way communication. Social platforms, collaborative tools, and media-sharing services defined this era. Examples include Facebook, YouTube, and Gmail.

**Web 3.0 (2010s to Present)** aims to make web content machine-readable through semantic web technologies. AI, machine learning, and personalisation algorithms are central to this generation. Emerging technologies include decentralised applications (dApps) on blockchain and intelligent assistants.

### Evolution of Web Architecture

**Monolithic Architecture** builds the entire application (UI, business logic, data access) as a single unit. It is straightforward for small projects but becomes difficult to scale, entire application must be scaled even when only one component experiences high load. A single defect can crash the entire system. WordPress is a well-known example.

![Monolithic Architecture](/images/unit-4/monolithic.webp)

**Single Page Architecture**

A Single Page Application (SPA) is a web application architecture that updates the current page dynamically rather than requesting entirely new pages from the server. When a user interacts with the interface, the SPA fetches only the required data, preventing full page reloads.

![Single Page Architecture](/images/unit-1/spa.webp)

**Microservices Architecture** decomposes an application into small, independent services communicating via APIs. Each service manages its own data store and can use a different technology stack. This enables high scalability and fault tolerance but introduces operational complexity. Netflix and Amazon use this architecture.

![Microservices Architecture](/images/unit-4/microservices.webp)

**Event-Driven Architecture (EDA)** has services communicating indirectly by emitting and consuming events through a message broker (e.g., Apache Kafka, RabbitMQ). This provides extreme decoupling and real-time responsiveness but makes tracing logic flow more difficult.

![Event-Driven Architecture](/images/unit-1/event-driven.webp)

**Serverless Architecture (Functions as a Service)** allows developers to write individual functions (e.g., AWS Lambda) triggered by events, while the cloud provider manages all server infrastructure and employs a pay-per-execution billing model. Drawbacks include cold start latency and vendor lock-in.

![Serverless Architecture](/images/unit-1/serverless.webp)

---

## 1.2 Client-Server Architecture, HTTP, HTTPS, URLs, DNS, and Web Browsers

### The Request/Response Model

**Static Request/Response:** The user enters a URL, the browser resolves the domain via DNS, sends an HTTP request, the web server locates the resource, and returns it in an HTTP response. The browser then renders the document.

![Basic Request/Response Procedure](/images/unit-1/basic-req-res.webp)

**Dynamic Request/Response:** The web server identifies the requested resource as a script file (e.g., PHP). The script is passed to the interpreter, which may execute SQL statements against a database. The database returns results, the interpreter generates final HTML, and the server returns it to the browser.

![Dynamic Request/Response Procedure](/images/unit-1/dynamic-req-res.webp)

### Client-Server Architecture

Client-server architecture is a distributed computing model where tasks are divided between clients (service requesters) and servers (service providers). The client handles the user interface and sends requests (web browsers, mobile applications). The server processes requests, executes business logic, manages data, and returns responses (web servers, database servers).

**Single-Tier Architecture** has the UI, application logic, and data storage all in a single unit on one machine.

![Monolithic Client-Server Architecture](/images/unit-1/monolithic-client-server.webp)

**Two-Tier Architecture** divides the application into a client tier (UI) and a server tier (logic and storage), communicating directly.

![Two-tier Client-Server Architecture](/images/unit-1/two-tier-client-server.webp)

**Multi-Tier (N-Tier) Architecture** divides the application into three or more tiers: presentation, application (business logic), and data tier. Additional tiers may include caching layers, load balancers, and message queues.

![Three-tier Client-Server Architecture](/images/unit-1/three-tier-client-server.webp)

Advantages include centralised management, horizontal scalability, independent development of client and server, centralised authentication, and streamlined backup. Disadvantages include single point of failure at the server, network congestion under heavy load, design complexity in multi-tier systems, and significant infrastructure cost.

### HTTP (Hypertext Transfer Protocol)

HTTP is the foundational application-layer protocol for web communication. It is stateless (each request is independent), follows a request-response model, is text-based, and operates on TCP port 80.

#### HTTP Request Structure

![HTTP Request](/images/unit-1/http-req.webp)

An HTTP request consists of:

1. **Request Line** containing the method (GET, POST, etc.), request URI, and HTTP version.
2. **Request Headers** as key-value metadata pairs (User-Agent, Accept, cookies, etc.).
3. **Blank Line** separating headers from the body.
4. **Request Body (optional)** containing data for methods like POST and PUT.

![HTTP Request Example](/images/unit-1/http-req2.webp)

#### HTTP Response Structure

An HTTP response consists of:

1. **Status Line** with HTTP version, status code, and reason phrase.
2. **Response Headers** including Content-Type, Content-Length, Server, Date, Last-Modified, ETag, Accept-Ranges, and Connection.
3. **Blank Line** separating headers from the body.
4. **Response Body** with the actual content (HTML, JSON, image, etc.).

![HTTP Response](/images/unit-1/http-res.webp)

![HTTP Response Example](/images/unit-1/http-res2.webp)

#### HTTP Methods

| Method      | Purpose            | Description                                      |
| :---------- | :----------------- | :----------------------------------------------- |
| **GET**     | Retrieve data      | Requests a resource; read-only, no side effects  |
| **POST**    | Submit data        | Sends data to create a new resource              |
| **PUT**     | Update data        | Replaces an existing resource entirely           |
| **PATCH**   | Partial update     | Modifies part of an existing resource            |
| **DELETE**  | Remove data        | Deletes the specified resource                   |
| **HEAD**    | Retrieve headers   | Identical to GET but returns only headers        |
| **OPTIONS** | Query capabilities | Describes communication options for the resource |

The HEAD method is useful for checking cache validity, determining file size before download, and testing link validity.

#### HTTP Status Codes

**1xx (Informational):** 100 Continue (client may send body), 101 Switching Protocols (e.g., upgrading to WebSocket).

**2xx (Success):** 200 OK (request succeeded), 201 Created (new resource created), 204 No Content (success with no body).

**3xx (Redirection):** 301 Moved Permanently, 302 Found (temporary redirect), 304 Not Modified (use cached copy).

**4xx (Client Errors):** 400 Bad Request, 401 Unauthorized (no valid credentials), 403 Forbidden (authenticated but lacks permission), 404 Not Found, 429 Too Many Requests.

**5xx (Server Errors):** 500 Internal Server Error, 502 Bad Gateway (invalid upstream response), 503 Service Unavailable (overload or maintenance).

### HTTPS (HTTP Secure)

HTTPS uses TLS encryption to protect data. It provides encryption (prevents eavesdropping), authentication (server identity verified via digital certificate from a Certificate Authority), and data integrity (prevents tampering). It operates on TCP port 443. HTTPS is required for modern browser APIs such as geolocation, camera access, and service workers.

### URLs (Uniform Resource Locators)

A URL identifies a resource on the Web. Its structure is:

```
https://www.example.com:443/path/to/resource.html?key1=val1&key2=val2#section
```

| Component             | Example                  | Description                                                 |
| :-------------------- | :----------------------- | :---------------------------------------------------------- |
| **Protocol (scheme)** | `https://`               | Method used to access the resource                          |
| **Subdomain**         | `www`                    | Optional prefix to the domain name                          |
| **Domain name**       | `example`                | Human-readable name of the host                             |
| **Top-Level Domain**  | `.com`                   | Highest level in the DNS hierarchy                          |
| **Port**              | `:443`                   | Network port; defaults to 80 (HTTP) or 443 (HTTPS)          |
| **Path**              | `/path/to/resource.html` | Location of the resource on the server                      |
| **Query string**      | `?key1=val1&key2=val2`   | Key-value parameters; starts with `?`, separated by `&`     |
| **Fragment**          | `#section`               | Points to a section within the document; not sent to server |

**URL Encoding:** Special characters must be percent-encoded. Space becomes `%20` or `+`, `&` becomes `%26`, `=` becomes `%3D`, `#` becomes `%23`.

### DNS (Domain Name System)

DNS translates human-readable domain names (e.g., `www.example.com`) into IP addresses (e.g., `192.0.2.1`). It is often called "the phonebook of the Internet."

**DNS Resolution Process:** Browser cache check, OS cache check, recursive DNS resolver query (typically operated by ISP), root nameserver query, TLD nameserver query, authoritative nameserver returns the IP, browser establishes connection.

**DNS Record Types:**

| Record    | Purpose                                    | Example                            |
| :-------- | :----------------------------------------- | :--------------------------------- |
| **A**     | Maps domain to IPv4 address                | `example.com` to `192.0.2.1`       |
| **AAAA**  | Maps domain to IPv6 address                | `example.com` to `2001:0db8::1`    |
| **CNAME** | Alias pointing to another domain           | `www.example.com` to `example.com` |
| **MX**    | Mail server for the domain                 | Mail server for email routing      |
| **TXT**   | Text data for verification, email security | SPF, DKIM, domain verification     |
| **NS**    | Authoritative nameservers for the domain   | Nameserver delegation              |

SPF records specify which servers are authorised to send email on behalf of a domain. DKIM records publish public keys to verify digital signatures on outgoing emails. Domain verification TXT records prove ownership to third-party services.

**DNS Hierarchy:**

```
Root (.)
  └── Top-Level Domain (.com, .org, .np)
      └── Second-Level Domain (example.com)
          └── Subdomain (www.example.com)
```

DNS responses are cached at browser, OS, and ISP resolver levels. Each record has a TTL (Time to Live) specifying how long it should be cached.

### Web Browsers

A web browser retrieves, renders, and enables navigation of web resources. It interprets HTML, CSS, and JavaScript.

**Browser Rendering Pipeline:**

1. HTML Parsing and DOM Construction.
2. CSS Parsing and CSSOM Construction.
3. Render Tree Construction (combining DOM and CSSOM, excluding invisible elements).
4. Layout (Reflow) to calculate position and dimensions.
5. Painting to convert elements into pixels.
6. Compositing to merge layers for the final image.

---

## 1.3 Html basics: Syntax, tags, attributes, forms and inputs, tables, lists, multimedia, semantic HTML5 elements

### Introduction to HTML

HTML (HyperText Markup Language) is the standard markup language for defining the structure and content of web pages. It uses elements (defined by tags) and attributes. HTML is not a programming language but a declarative language that tells the browser what content exists and how it is structured. HTML5 is the current version.

### HTML Document Structure

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Webpage</title>
  </head>
  <body>
    <h1>Welcome to my webpage</h1>
  </body>
</html>
```

- `<!DOCTYPE html>` declares the document as HTML5.
- `<html lang="en">` is the root element. The `lang` attribute assists screen readers and search engines.
- `<head>` contains metadata: `<meta charset="UTF-8">` for character encoding, `<meta name="viewport" ...>` for responsive design and `<title>` for the page title.
- `<body>` contains all visible content.

### Tags and Attributes

Most elements have an opening tag, content, and a closing tag (e.g., `<p>...</p>`). Self-closing (void) elements have no content or closing tag (e.g., `<br />`, `<hr />`, `<img />`, `<input />`). Attributes provide additional information using `attribute="value"` syntax within the opening tag.

| Element          | Description                        |
| :--------------- | :--------------------------------- |
| `<p>`            | Paragraph of text                  |
| `<h1>` to `<h6>` | Headings, from largest to smallest |
| `<br />`         | Line break (self-closing)          |
| `<hr />`         | Horizontal rule (self-closing)     |

Example:

```html
<input type="number" placeholder="Enter your age" />
```

### Lists

**Unordered Lists (`<ul>`)** display items with bullet markers. Marker styles include `disc` (default), `square`, and `circle`.

**Ordered Lists (`<ol>`)** display items with sequential markers. Numbering types include `1` (Arabic, default), `A` (uppercase letters), `a` (lowercase), `I` (uppercase Roman), and `i` (lowercase Roman).

**List Items (`<li>`)** define individual entries within either list type.

```html
<ul type="square">
  <li>First item</li>
  <li>Second item</li>
</ul>

<ol type="A">
  <li>First item</li>
  <li>Second item</li>
</ol>
```

Lists within `<nav>` elements are commonly used for site navigation menus.

### Hyperlinks

The `<a>` element creates hyperlinks. External link: `<a href="https://www.youtube.com">Visit YouTube</a>`. Internal link: `<a href="about_us.html">About Us</a>`.

The `href` attribute specifies the destination URL. The `target` attribute controls where the link opens: `_self` (same tab, default) or `_blank` (new tab).

**Bookmark links** navigate to a specific section within the same page by referencing an element's `id` with `#`:

```html
<a href="#introduction">Jump to Introduction</a>
<!-- further down the page -->
<h2 id="introduction">Introduction</h2>
```

**Email links** use `mailto:` scheme: `<a href="mailto:info@example.com">Send Email</a>`.

### Semantic HTML5 Elements

_What are semantic HTML5 elements? Explain. [4] (2082 Chaitra, Regular - BEI)_

_Why do we need semantic elements? [2] (2082 Chaitra, Regular - BCT)_

_Explain the concept of semantic web. [4] (Model Question)_

Semantic elements describe the purpose and meaning of their content, unlike generic containers like `<div>` and `<span>` that carry no inherent meaning. They improve accessibility (screen readers understand page structure), SEO (search engines better index content), and maintainability (developers understand layout from markup).

| Element     | Purpose                                                                    |
| :---------- | :------------------------------------------------------------------------- |
| `<header>`  | Introductory content or navigation links at the top of the page or section |
| `<nav>`     | A section containing navigation links                                      |
| `<main>`    | The dominant content of the document; should appear only once per page     |
| `<section>` | A thematic grouping of content, typically with a heading                   |
| `<article>` | Self-contained content that could be independently distributed             |
| `<aside>`   | Content tangentially related to the surrounding content (e.g., sidebar)    |
| `<footer>`  | Footer content such as copyright, contact information, or related links    |

```html
<header>
  <h1>Website Title</h1>
  <nav>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>

<main>
  <section>
    <h2>Introduction</h2>
    <p>Introductory content goes here.</p>
  </section>

  <section>
    <h2>Articles</h2>
    <article>
      <h3>Article Title</h3>
      <p>Article content goes here.</p>
    </article>
  </section>

  <aside>
    <h2>Related Information</h2>
    <p>Supplementary content relevant to the main content.</p>
  </aside>
</main>

<footer>
  <p>&copy; 2024 My Website. All rights reserved.</p>
</footer>
```

#### Semantic Web

The Semantic Web is an extension of the World Wide Web envisioned by Tim Berners-Lee. The traditional web is a "Web of Documents" designed for humans, while the Semantic Web is a "Web of Data" designed to be read and understood by machines. Information is structured so that computers can understand what the data means, not just where it is. Machines can understand context and intent, so search engines match results by meaning rather than just keywords. Data across different systems can communicate, enabling interoperability, and machines can reason and draw conclusions.

For example, on the traditional web, planning a trip requires manually searching conference dates, nearby hotels, and restaurants. On the Semantic Web, an automated agent could read metadata like `Event: Conference`, `Location: Tokyo Big Sight`, `Dates: Oct 12-14` and cross-reference it with calendar, hotel, and restaurant databases automatically.

**RDF (Resource Description Framework)** is the foundational data model. It breaks down knowledge into triples: Subject (the thing), Predicate (the relationship), and Object (the value or related thing). For example, "Albert Einstein was born in Germany" where Subject is `Albert Einstein`, Predicate is `born_in`, and Object is `Germany`. These are URIs that point to universally agreed definitions, preventing ambiguity.

![RDF Example](images/unit-1/rdf.webp)

**OWL (Web Ontology Language)** is built on top of RDF and adds reasoning capabilities. It allows defining classes, properties, and rules. OWL supports equivalence (e.g., `Zip_Code` in System A means the same as `PostalCode` in System B), hierarchy (a `Dog` is a subclass of `Mammal`, so if Fido is a Dog, OWL deduces Fido is a Mammal), and characteristics (if `is_married_to` is symmetric, then John married to Jane implies Jane married to John).

![OWL Example](images/unit-1/owl.webp)

### Forms and Input Elements

_Create an HTML form that includes Student Roll Number (Number), Student Name (Text), Student Faculty (Select field with options Computer, Electronics and Electrical Engineering) and a submit button. [4] (2082 Chaitra, Regular - BCT)_

_Design an HTML form for student registration with the following: name, email, phone, program selection (dropdown), and a submit button. [4] (Model Question)_

HTML forms collect user input and submit it to a server. The `<form>` element is the container. The `action` attribute specifies the submission URL, and the `method` attribute specifies the HTTP method (`get` or `post`).

**HTML Input Types:**

| Input Type | Description                   | Key Attributes                |
| :--------- | :---------------------------- | :---------------------------- |
| `text`     | Single-line text input        | `maxlength`, `placeholder`    |
| `number`   | Numeric input with spinner    | `min`, `max`, `step`          |
| `password` | Masks characters              | `minlength`, `maxlength`      |
| `email`    | Validates email format        | `placeholder`                 |
| `checkbox` | Boolean toggle                | `checked`                     |
| `radio`    | Single selection from a group | `name` (groups buttons), `id` |
| `date`     | Date picker                   | `min`, `max`                  |
| `time`     | Time picker                   |                               |
| `color`    | Colour picker                 |                               |
| `file`     | File upload                   | `accept`, `multiple`          |
| `submit`   | Submits the form              | `value`                       |
| `reset`    | Resets all fields             | `value`                       |

Additional form elements: `<label>` associates text with a control (its `for` matches the input's `id`), `<select>` creates a dropdown with `<option>` elements, and `<textarea>` creates a multi-line input with `rows` and `cols` attributes.

_Create an HTML form that includes Student Roll Number (Number), Student Name (Text), Student Faculty (Select field with options Computer, Electronics and Electrical Engineering) and a submit button. [4] (2082 Chaitra, Regular - BCT)_

```html
<form action="#" method="post">
  <label for="roll">Student Roll Number:</label><br />
  <input type="number" id="roll" name="roll" required /><br /><br />

  <label for="name">Student Name:</label><br />
  <input type="text" id="name" name="name" required /><br /><br />

  <label for="faculty">Student Faculty:</label><br />
  <select id="faculty" name="faculty" required>
    <option value="">Select a faculty</option>
    <option value="computer">Computer</option>
    <option value="electronics">Electronics</option>
    <option value="electrical">Electrical Engineering</option></select
  ><br /><br />

  <button type="submit">Submit</button>
</form>
```

_Design an HTML form for student registration with the following: name, email, phone, program selection (dropdown), and a submit button. [4] (Model Question)_

```html
<form action="#" method="post">
  <label for="name">Name:</label><br />
  <input type="text" id="name" name="name" required /><br /><br />

  <label for="email">Email:</label><br />
  <input type="email" id="email" name="email" required /><br /><br />

  <label for="phone">Phone:</label><br />
  <input type="text" id="phone" name="phone" required /><br /><br />

  <label for="program">Program:</label><br />
  <select id="program" name="program" required>
    <option value="">Select a program</option>
    <option value="bct">BCT</option>
    <option value="bei">BEI</option>
    <option value="bce">BCE</option></select
  ><br /><br />

  <button type="submit">Submit</button>
</form>
```

The `required` attribute prevents form submission if the field is empty. The `name` attribute on radio buttons groups them so only one can be selected.

### Tables

HTML tables organise data into rows and columns. They should be used for tabular data, not page layout.

| Element     | Purpose                                   |
| :---------- | :---------------------------------------- |
| `<table>`   | Container for the entire table            |
| `<caption>` | Title or description of the table         |
| `<thead>`   | Groups header rows                        |
| `<tbody>`   | Groups data rows                          |
| `<tfoot>`   | Groups footer rows                        |
| `<tr>`      | Defines a table row                       |
| `<th>`      | Header cell (bold and centred by default) |
| `<td>`      | Data cell                                 |

```html
<table>
  <caption>
    Student Records
  </caption>
  <thead>
    <tr>
      <th>First Name</th>
      <th>Last Name</th>
      <th>Gender</th>
      <th>Year of Birth</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Albert</td>
      <td>Einstein</td>
      <td>Male</td>
      <td>1879</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="4">End of records</td>
    </tr>
  </tfoot>
</table>
```

**Cell Spanning:** `colspan` makes a cell extend across multiple columns. `rowspan` makes a cell extend across multiple rows. When a cell spans rows, subsequent rows must omit the cell in the occupied column.

Add following styles to the table:

```css
<style>
  table {
    border-collapse: collapse;
    width: 600px;
    text-align: center;
  }
  th,
  td {
    border: 1px solid black;
    padding: 10px;
  }
</style>
```

### Multimedia Elements

**Images:** The `<img>` element is self-closing. `src` specifies the image path, `alt` provides alternative text for accessibility and SEO, and `height`/`width` set dimensions.

```html
<img src="images/building.webp" height="300" alt="Brandenburg Gate in Berlin" />
```

**Audio:** The `<audio>` element embeds sound. `src` specifies the audio path, `controls` displays playback controls.

```html
<audio src="audio.mp3" controls></audio>
```

**Video:** The `<video>` element embeds video. `src` specifies the video path, `controls` displays playback controls, `width`/`height` set dimensions.

```html
<video src="movie.mp4" controls width="320" height="240"></video>
```

---

## 1.4 CSS Basics: Selectors, Properties, Values, Box Model

### Adding CSS to HTML

CSS (Cascading Style Sheets) controls the visual presentation of HTML documents. It separates presentation from structure.

CSS can be applied in three ways:

- **Inline CSS** is applied via the `style` attribute on an element (e.g., `<h2 style="color: blue;">`). It has the highest specificity.
- **Internal CSS** is written inside a `<style>` element in the `<head>`. It affects only the current document.
- **External CSS** is written in a separate `.css` file linked via `<link rel="stylesheet" href="style.css">`. This is the preferred method.

Inline CSS overrides internal and external CSS. When internal and external conflict, the one declared last takes precedence.

### Selectors

| Selector  | Syntax               | Specificity | Description                                       |
| :-------- | :------------------- | :---------- | :------------------------------------------------ |
| Universal | `*`                  | Lowest      | Selects all elements                              |
| Element   | `p`, `h1`            | Lower       | Selects all instances of a tag                    |
| Class     | `.classname`         | Low         | Selects elements with a given class (reusable)    |
| Attribute | `input[type="text"]` | Medium      | Selects elements matching an attribute condition  |
| ID        | `#idname`            | High        | Selects a single element with a given ID (unique) |

Specificity order (ascending): element selectors, class/attribute selectors, ID selectors, inline styles. The `!important` declaration overrides all specificity.

### Colours

CSS colour notations include named colours (`red`, `blue`), hexadecimal (`#ff5733`), RGB (`rgb(255, 87, 51)`), HSL (`hsl(9, 100%, 60%)`), and RGBA/HSLA with alpha transparency (e.g., `rgba(200, 0, 0, 0.7)`).

### The Box Model

Every HTML element is a rectangular box with four layers:

1. **Content** is the innermost area.
2. **Padding** is space between content and border (background extends through it).
3. **Border** is a line surrounding the padding (configurable width, style, colour).
4. **Margin** is space outside the border separating elements (transparent).

![Box Model](/images/unit-1/box_model.webp)

**Box sizing:** With `content-box` (default), `width` applies only to content, so total width = width + padding + border. With `border-box`, `width` includes content, padding, and border, making sizing predictable. Standard practice is `* { box-sizing: border-box; }`.

```css
/* content-box: total = 200 + 40 + 20 = 260px */
.contentBox {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 10px solid black;
}
/* border-box: total = 200px */
.borderBox {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 10px solid black;
}
```

Margin shorthand accepts one to four values (all sides, vertical/horizontal, or top/right/bottom/left clockwise). Adjacent vertical margins collapse. Padding follows the same shorthand but does not collapse.

### Text and Font Properties

Text properties: `text-align` (left, center, right, justify), `text-decoration` (underline, overline, line-through, none), `text-transform` (uppercase, lowercase, capitalize).

Font properties: `font-family` specifies a prioritised font list with a generic fallback. `font-size` sets type size. `font-weight` controls thickness (100 to 900 or keywords). `line-height` sets line spacing.

Google Fonts can be included via a `<link>` element and referenced in `font-family`.

### Borders and Border Radius

Border properties (`border-width`, `border-style`, `border-color`) can be set per side. Shorthand: `border: 10px solid black`. `border-radius` creates rounded corners. A value of `50%` on a square element creates a circle.

---

## 1.5 CSS Framework: Bootstrap

Bootstrap is a free, open-source CSS framework for responsive, mobile-first front-end development. It provides a pre-built grid system, reusable components, utility classes, and responsive breakpoints.

### Getting Started

Bootstrap is included via CDN:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css"
  rel="stylesheet"
/>
```

The JavaScript bundle for interactive components is included before the closing `</body>`:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js"></script>
```

### Responsive Breakpoints

| Breakpoint  | Class Prefix | Viewport Width  | Container Width |
| :---------- | :----------- | :-------------- | :-------------- |
| Extra small | (none)       | less than 576px | 100%            |
| Small       | `sm`         | 576px or more   | 540px           |
| Medium      | `md`         | 768px or more   | 720px           |
| Large       | `lg`         | 992px or more   | 960px           |
| X-Large     | `xl`         | 1200px or more  | 1140px          |
| XX-Large    | `xxl`        | 1400px or more  | 1320px          |

### The 12-Column Grid System

Bootstrap uses a 12-column grid system. A `row` is a horizontal group of columns. Column classes specify how many of the 12 columns an element should span. Different column widths can be specified for different breakpoints.

```html
<!-- Two equal columns -->
<div class="container">
  <div class="row">
    <div class="col-6">Column 1 (6/12)</div>
    <div class="col-6">Column 2 (6/12)</div>
  </div>
</div>

<!-- Responsive: full-width on mobile, sidebar/main on medium+ -->
<div class="container">
  <div class="row">
    <div class="col-12 col-md-4 bg-primary">Sidebar</div>
    <div class="col-12 col-md-8 bg-secondary">Main Content</div>
  </div>
</div>
```

`col-12 col-md-4` means the element takes full width on small screens and 4/12 on medium and larger screens. Using `col` without a number distributes space equally among columns.

---

## Tutorial: Flexbox, Grid, Media queries

### CSS Flexbox

Flexbox is a one-dimensional layout model designed to distribute space and align items along a single axis (either a row or a column). Setting `display: flex` on a parent element turns it into a flex container, and its direct children automatically become flex items.

```text
+-------------------------------------------------------+
| Flex Container (display: flex)                        |
|   Main Axis (flex-direction: row) ----------------->  |
|   +------------+   +------------+   +------------+    |
|   | Flex Item  |   | Flex Item  |   | Flex Item  |    |
|   +------------+   +------------+   +------------+    |
|   | Cross Axis (perpendicular)                        |
+---v---------------------------------------------------+
```

#### Flex Container Properties

| Property          | Common Values                                                                       | Purpose                                                   |
| :---------------- | :---------------------------------------------------------------------------------- | :-------------------------------------------------------- |
| `display`         | `flex`, `inline-flex`                                                               | Enables a flex formatting context on the container        |
| `flex-direction`  | `row` (default), `row-reverse`, `column`, `column-reverse`                          | Sets the direction of the main axis                       |
| `justify-content` | `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly` | Aligns items along the **main axis**                      |
| `align-items`     | `stretch` (default), `flex-start`, `flex-end`, `center`, `baseline`                 | Aligns items along the **cross axis**                     |
| `flex-wrap`       | `nowrap` (default), `wrap`, `wrap-reverse`                                          | Allows items to wrap onto multiple lines                  |
| `gap`             | Length values (e.g., `16px`, `1rem 2rem`)                                           | Sets spacing between flex items (`row-gap`, `column-gap`) |

#### Flex Item Properties

| Property      | Common Values                                         | Purpose                                                    |
| :------------ | :---------------------------------------------------- | :--------------------------------------------------------- |
| `flex-grow`   | Number (default `0`)                                  | Defines how much an item grows to fill available space     |
| `flex-shrink` | Number (default `1`)                                  | Defines how much an item shrinks when space is constrained |
| `flex-basis`  | Length or `auto` (default `auto`)                     | Sets the initial size of an item before space distribution |
| `flex`        | Shorthand (e.g., `1`, `1 1 250px`)                    | Combines `flex-grow`, `flex-shrink`, and `flex-basis`      |
| `align-self`  | `auto`, `flex-start`, `center`, `flex-end`, `stretch` | Overrides the container's `align-items` for one item       |
| `order`       | Integer (default `0`)                                 | Changes the visual display order without altering HTML     |

#### Flexbox Example: Navigation Bar and Centred Hero

```html
<nav class="navbar">
  <div class="brand">MySite</div>
  <ul class="nav-links">
    <li><a href="#home">Home</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  padding: 16px 24px;
  background-color: #1e293b;
  color: #ffffff;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 20px;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: #ffffff;
  text-decoration: none;
}
```

To centre an element both vertically and horizontally inside a container, Flexbox requires only three rules:

```css
.center-box {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 200px;
}
```

### CSS Grid Layout

CSS Grid is a two-dimensional layout model that controls rows and columns simultaneously. Setting `display: grid` on a parent creates a grid container, and its direct children become grid items.

#### Grid Container and Item Properties

| Property                | Example Value                                 | Purpose                                           |
| :---------------------- | :-------------------------------------------- | :------------------------------------------------ |
| `display`               | `grid`, `inline-grid`                         | Establishes a grid formatting context             |
| `grid-template-columns` | `200px 1fr 2fr`, `repeat(3, 1fr)`             | Defines the number and width of columns           |
| `grid-template-rows`    | `auto 1fr auto`                               | Defines the height of rows                        |
| `gap`                   | `20px`, `16px 24px`                           | Sets spacing between grid rows and columns        |
| `grid-template-areas`   | `"header header" "sidebar main"`              | Names grid regions for readable layout placement  |
| `grid-column`           | `1 / 3`, `span 2`                             | Controls which columns an item spans              |
| `grid-row`              | `1 / 3`, `span 2`                             | Controls which rows an item spans                 |
| `justify-items`         | `start`, `end`, `center`, `stretch` (default) | Aligns items horizontally within their grid cells |
| `align-items`           | `start`, `end`, `center`, `stretch` (default) | Aligns items vertically within their grid cells   |

**The `fr`, `repeat()`, and `minmax()` Helpers:**

- The `fr` unit represents a **fraction** of the available free space in the grid container (`1fr 2fr` gives the second column twice the remaining width of the first).
- `repeat(3, 1fr)` creates three equal-width columns without repeating `1fr` three times.
- `repeat(auto-fit, minmax(220px, 1fr))` automatically fits as many columns as possible where each column is at least `220px` wide and shares remaining space equally.

#### Grid Example: Multi-Column Card Layout and Spanning

```html
<section class="card-grid">
  <article class="card featured">Featured Project</article>
  <article class="card">Project 2</article>
  <article class="card">Project 3</article>
  <article class="card">Project 4</article>
</section>
```

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.card {
  padding: 20px;
  background-color: #f1f5f9;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
}

.featured {
  grid-column: span 2;
  background-color: #dbeafe;
}
```

### CSS Media Queries

Media queries apply CSS rules conditionally based on device or viewport properties, allowing a single HTML document to adapt to different screen sizes.

**Viewport Meta Tag:** Always include the viewport `<meta>` tag inside `<head>` so mobile browsers report the actual device width instead of scaling down a desktop layout:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

**Syntax:**

```css
@media media-type and (media-feature) {
  /* Styles applied when the condition matches */
}
```

- **Media types:** `all` (default), `screen` (monitors, tablets, phones), `print` (print preview and printed pages).
- **Common media features:** `min-width`, `max-width`, `orientation` (`portrait` or `landscape`), and `prefers-color-scheme` (`light` or `dark`).
- **Logical operators:** `and` combines conditions (`screen and (min-width: 768px)`), `,` acts as logical OR, and `not` negates a query.

#### Mobile-First vs Desktop-First Approach

- **Mobile-first (recommended):** Write base styles for small screens first, then add complexity for larger screens using `min-width`. This keeps mobile styles lightweight and matches frameworks like Bootstrap.
- **Desktop-first:** Write base styles for large screens first, then override them for smaller screens using `max-width`.

```css
/* Mobile-first: single column by default */
.grid-layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* Tablet (768px and above): two columns */
@media screen and (min-width: 768px) {
  .grid-layout {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop (992px and above): three columns */
@media screen and (min-width: 992px) {
  .grid-layout {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

---

## Lab: Portfolio Website

This lab guide walks through building a responsive, mobile-first portfolio website from scratch using HTML and CSS. The project demonstrates practical application of selectors, the box model, Flexbox, Grid, pseudo-elements, transitions, background images, media queries, and CSS variables.

![Portfolio Project Output by Bidur Sapkota](/images/unit-1/7-html-css-op.webp "Portfolio Project Output – Blog by Bidur Sapkota")

_Figure: The completed portfolio website._

### Project Structure

```text
project/
├── index.html
├── css/
│   ├── globals.css
│   ├── common.css
│   ├── sidebar.css
│   ├── hero.css
│   ├── about.css
│   ├── work-count.css
│   ├── skills.css
│   └── contact.css
└── images/
    ├── profile.png
    ├── bg.jpg
    └── photo.jpg
```

### Step 1: HTML Setup and Global Styles

Create `index.html` with the basic HTML5 structure, linking Google Fonts (Playfair Display and Quicksand), Font Awesome for icons, and the stylesheet `css/globals.css`.

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Bidur Sapkota - Portfolio</title>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Quicksand:wght@300;400;500;600;700&display=swap"
      rel="stylesheet"
    />

    <!-- Font Awesome -->
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
    />

    <!-- Stylesheets -->
    <link rel="stylesheet" href="css/globals.css" />
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```

_Listing: Initial HTML setup with Google Fonts, Font Awesome, and global stylesheet._

`globals.css` resets default browser styles and establishes baseline typography:

```css
* {
  box-sizing: border-box;
}
html {
  scroll-behavior: smooth;
}
body {
  font-family: "Quicksand", sans-serif;
  margin: unset;
}
a {
  text-decoration: none;
}
h1,
h2,
h3,
p {
  all: unset;
  display: block;
}
ul,
li {
  all: unset;
}
```

_Listing: Global CSS reset removing default margins, list styles, and heading formatting._

### Step 2: Hero Section

The hero section uses a full-viewport background image, Flexbox for centring, and custom typography:

```html
<section id="hero">
  <h1 class="hero__job">
    Hi! <br />
    I am Bidur, <br />
    Full Stack Developer
  </h1>
  <h2 class="hero__edu">Electronics, Communication and Information Engineer</h2>
  <button class="hero__btn">Download CV <i class="fa fa-download"></i></button>
</section>
```

```html
<link rel="stylesheet" href="css/hero.css" />
```

```css
#hero {
  background: #efe7ec url("../images/photo.jpg") no-repeat right bottom /
    contain;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  padding: 0 30px;
}
.hero__job {
  font-family: "Playfair Display", serif;
  font-size: 28px;
  line-height: 1.3;
  font-weight: 700;
  margin-bottom: 20px;
}
.hero__edu {
  font-family: "Quicksand", sans-serif;
  line-height: 1.5;
  margin-bottom: 50px;
  font-weight: 300;
  color: black;
}
.hero__btn {
  width: 300px;
  font-size: 12px;
  letter-spacing: 2px;
  font-weight: normal;
  padding: 10px 15px;
  text-transform: uppercase;
  font-family: "Quicksand", sans-serif;
  border-radius: 2px;
  border: 1px solid black;
  cursor: pointer;
  background-color: transparent;
}
```

_Listing: Hero section HTML and CSS. Flexbox vertically and horizontally positions the content over a background image._

### Step 3: Reusable Section Styles

A `common.css` stylesheet defines shared classes for section titles and subtitles used throughout the page:

```html
<link rel="stylesheet" href="css/common.css" />
```

```css
.section {
  margin-top: 100px;
  padding: 15px;
}
.section__title {
  display: block;
  margin-bottom: 15px;
  font-size: 10px;
  text-transform: uppercase;
  color: #999999;
  font-weight: 500;
  letter-spacing: 5px;
}
.section__subtitle {
  margin-bottom: 45px;
  font-size: 18px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 5px;
  line-height: 1.8;
  color: black;
  font-family: "Playfair Display", serif;
}
```

_Listing: Reusable section heading styles applied across about, skills, and contact sections._

### Step 4: About Section

The about section uses a card-based layout with colour-differentiated service boxes using `:nth-child()` pseudo-classes:

```html
<section id="about" class="section">
  <span class="section__title">about us</span>
  <h2 class="section__subtitle">who am i?</h2>

  <p class="about__description">
    <strong>Hi! I am Your Name</strong>
    Lorem ipsum dolor sit amet consectetur adipisicing elit. Voluptatum, sint
    dolorem. Animi nemo officia dolores harum.
  </p>

  <p class="about__description">
    Lorem ipsum dolor sit amet consectetur adipisicing elit. Eius soluta
    laudantium, illo iusto aliquid recusandae.
  </p>

  <div class="about__skills">
    <div class="about__box">
      <i class="fa-solid fa-ear-listen"></i>
      <h3>Graphic design</h3>
    </div>
    <div class="about__box">
      <i class="fa-solid fa-globe"></i>
      <h3>web design</h3>
    </div>
    <div class="about__box">
      <i class="fa-solid fa-database"></i>
      <h3>Software</h3>
    </div>
    <div class="about__box">
      <i class="fa-solid fa-mobile"></i>
      <h3>application</h3>
    </div>
  </div>

  <div class="about__happy">
    <h2>I am happy to know you that 300+ projects done successfully!</h2>
    <button>hire me</button>
  </div>
</section>
```

```html
<link rel="stylesheet" href="css/about.css" />
```

```css
.about__description {
  font-family: "Quicksand", sans-serif;
  font-weight: normal;
  line-height: 1.8;
  color: rgba(0, 0, 0, 0.7);
  font-size: 16px;
  margin-bottom: 10px;
}
.about__description:last-of-type {
  margin-bottom: 40px;
}
.about__box {
  color: #fff;
  border-bottom: 2px solid #2c98f0;
  padding: 24px;
  box-shadow: 0px 0px 56px -8px rgba(0, 0, 0, 0.17);
  margin-bottom: 50px;
}
.about__box > i {
  margin-bottom: 20px;
  color: #2c98f0;
  font-size: 30px;
}
.about__box > h3 {
  font-size: 16px;
  font-family: "Quicksand", sans-serif;
  font-weight: 500;
  color: #000;
  margin-bottom: 30px;
  text-transform: capitalize;
}
.about__box:nth-child(2) {
  border-color: #ec5453;
}
.about__box:nth-child(2) > i {
  color: #ec5453;
}
.about__box:nth-child(3) {
  border-color: #f9bf3f;
}
.about__box:nth-child(3) > i {
  color: #f9bf3f;
}
.about__box:last-child {
  border-color: #a84cb8;
}
.about__box:last-child > i {
  color: #a84cb8;
}
.about__happy {
  padding: 30px;
  background: #f9bf3f;
}
.about__happy > h2 {
  font-family: "Playfair Display", serif;
  color: black;
  font-weight: normal;
  margin-bottom: 30px;
  line-height: 1.5;
  font-size: 30px;
}
.about__happy > button {
  font-family: "Quicksand", sans-serif;
  font-size: 16px;
  font-weight: normal;
  color: #000;
  text-transform: uppercase;
  letter-spacing: 1px;
  border: 1px solid black;
  padding: 2px 10px;
  background: transparent;
}
```

_Listing: Service cards with colour variations achieved through pseudo-class selectors._

### Step 5: Work Statistics Section

The work statistics section uses a parallax background image with a semi-transparent overlay created using the `::after` pseudo-element:

```html
<section id="work__count">
  <span>309</span>
  <span>cups of coffee</span>
  <span>356</span>
  <span>projects</span>
  <span>30</span>
  <span>clients</span>
  <span>10</span>
  <span>partners</span>
</section>
```

```html
<link rel="stylesheet" href="css/work-count.css" />
```

```css
#work__count {
  background-image: url("../images/bg.jpg");
  background-attachment: fixed;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  /* background: url("../images/bg.jpg") fixed center / cover no-repeat; */
  padding: 70px 15px;
  margin-top: 100px;
  position: relative;
}
#work__count::after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
  z-index: 0;
}
#work__count > span {
  display: block;
  text-align: center;
  z-index: 1;
  position: relative;
}
#work__count > :nth-child(odd) {
  font-size: 40px;
  font-family: "Quicksand", sans-serif;
  font-weight: 700;
  margin-bottom: 20px;
  color: white;
}
#work__count > :nth-child(even) {
  font-size: 14px;
  letter-spacing: 5px;
  text-transform: uppercase;
  font-family: "Quicksand", sans-serif;
  font-weight: normal;
  margin-bottom: 40px;
  color: rgba(255, 255, 255, 0.7);
}
```

_Listing: Parallax background with `::after` overlay and `:nth-child` alternating styles for statistics._

### Step 6: Skills Section

The skills section displays progress bars using `position: relative` on the bar container and `position: absolute` on the percentage label, with a `::after` pseudo-element creating a circular indicator at the end of each bar:

```html
<section id="skills" class="section">
  <span class="section__title">my speciality</span>
  <span class="section__subtitle">my skills</span>

  <p>
    Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt maiores
    ducimus id consequatur? Natus obcaecati.
  </p>

  <div class="skill__box">
    <div class="skill">
      <span>Photoshop</span>
      <div class="skill__percent__box">
        <div class="skill__percent">
          <span>75%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>React Js</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 60%; background: #ec5453; color: #ec5453"
        >
          <span>60%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>HTML5</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 85%; background: #f9bf3f; color: #f9bf3f"
        >
          <span>85%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>CSS3</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 90%; background: #a84cb8; color: #a84cb8"
        >
          <span>90%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>Wordpress</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 70%; background: #2fa499; color: #2fa499"
        >
          <span>70%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>SEO</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 80%; background: #4054b2; color: #4054b2"
        >
          <span>80%</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

```html
<link rel="stylesheet" href="css/skills.css" />
```

```css
#skills > p {
  font-family: "Quicksand", sans-serif;
  color: rgba(0, 0, 0, 0.7);
  font-weight: normal;
  line-height: 1.8;
  margin-top: 50px;
  margin-bottom: 15px;
}
.skill {
  margin-bottom: 20px;
}
.skill > span {
  font-size: 16px;
  font-family: "Quicksand", sans-serif;
  margin-bottom: 10px;
  color: black;
  font-weight: normal;
  display: block;
}
.skill__percent__box {
  background: #f2f3f7;
  border-radius: 8px;
}
.skill__percent {
  width: 75%;
  height: 6px;
  background: #2c98f0;
  border-radius: 8px;
  position: relative;
  color: #2c98f0;
}
.skill__percent::after {
  content: "";
  position: absolute;
  right: 0;
  top: -2px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: inherit;
}
.skill__percent > span {
  position: absolute;
  top: -22px;
  right: 0;
  color: inherit;
  font-size: 12px;
  line-height: 1.2;
  font-weight: 600;
}
```

_Listing: Skill progress bar with pseudo-element indicator and absolutely positioned label._

### Step 7: Contact Form

The contact form uses styled inputs with no default border outline and a coloured submit button:

```html
<section id="contact" class="section">
  <span class="section__title">get in touch</span>
  <h2 class="section__subtitle">contact</h2>

  <form
    action=""
    id="contactForm"
    class="contact__form"
    onsubmit="submitForm(event);"
  >
    <input
      type="text"
      placeholder="Name"
      id="name"
      name="name"
      class="contact__input"
    />
    <textarea
      id="message"
      class="contact__textarea"
      name="message"
      placeholder="Message"
      rows="4"
    ></textarea>
    <button class="contact__button" type="submit">Send Message</button>
  </form>
</section>
```

```html
<link rel="stylesheet" href="css/contact.css" />
```

```css
.contact__input,
.contact__textarea {
  height: 54px;
  width: 100%;
  font-family: "Quicksand", serif;
  font-size: 16px;
  font-weight: normal;
  padding: 10px 20px;
  line-height: 1.4;
  margin-bottom: 15px;
  background-color: #f2f3f7;
  border: none;
  outline: none;
}
.contact__textarea {
  resize: vertical;
  height: 130px;
}
.contact__button {
  cursor: pointer;
  background: #2c98f0;
  color: #fff;
  margin-bottom: 100px;
  font-size: 12px;
  text-transform: uppercase;
  font-weight: normal;
  font-family: "Quicksand", sans-serif;
  letter-spacing: 1px;
  border-radius: 2px;
  padding: 8px 15px;
  border: none;
}
```

_Listing: Contact form styling with consistent input appearance and a styled submit button._

### Step 8: Sidebar Navigation

The sidebar features a fixed-position panel with a hamburger toggle, profile image, navigation links, and an animated underline on hover using `::after`:

```html
<nav class="sidebar">
  <i id="hamburger" class="fa-solid fa-bars sidebar__hamburger"></i>

  <div class="sidebar__content">
    <img class="sidebar__image" src="images/profile.png" alt="Profile Image" />
    <h1 class="sidebar__name">Bidur Sapkota</h1>
    <h2 class="sidebar__job">Developer <span>in Nepal</span></h2>

    <ul class="sidebar__list">
      <li class="sidebar__list__item">
        <a href="#hero">home</a>
      </li>
      <li class="sidebar__list__item">
        <a href="#about">about</a>
      </li>
      <li class="sidebar__list__item">
        <a href="#skills">skills</a>
      </li>
      <li class="sidebar__list__item">
        <a href="#contact">contact</a>
      </li>
    </ul>

    <p class="sidebar__copyright">
      &copy; 2024 All rights reserved | Made with &#128150; by
      <span>Bidur</span>
    </p>
  </div>
</nav>
```

```html
<link rel="stylesheet" href="css/sidebar.css" />
```

```css
.sidebar__hamburger {
  padding: 30px 15px;
  position: fixed;
  top: 0;
  left: 0;
  cursor: pointer;
  transition-duration: 500ms;
  z-index: 50;
  font-size: 24px;
}
.sidebar__hamburger__translate {
  transform: translateX(300px);
}
.sidebar__content {
  width: 300px;
  height: 100vh;
  background: #f2f3f7;
  position: fixed;
  top: 0;
  left: -300px; /* initially 0 for dev*/
  overflow-y: scroll;
  transition-duration: 500ms;
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 50;
}
.sidebar__hamburger__translate + .sidebar__content {
  transform: translateX(300px);
}
.sidebar__image {
  width: 150px;
  height: 150px;
  object-fit: cover;
  border-radius: 50%;
  margin-top: 50px;
  margin-bottom: 30px;
}
.sidebar__name {
  font-size: 22px;
  color: black;
  margin-bottom: 7.5px;
  font-family: "Playfair Display", serif;
  font-weight: bold;
  text-transform: capitalize;
}
.sidebar__job {
  font-size: 12px;
  font-weight: normal;
  color: #2c98f0;
  text-transform: uppercase;
}
.sidebar__job > span {
  color: rgba(0, 0, 0, 0.7);
}
.sidebar__list {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 30px;
  margin-bottom: 50px;
}
.sidebar__list__item {
  font-size: 12px;
  letter-spacing: 1px;
  padding: 2px;
  margin-bottom: 10px;
  text-transform: uppercase;
  color: rgba(0, 0, 0, 0.7);
  position: relative;
  cursor: pointer;
}
.sidebar__list__item::after {
  content: "";
  width: 0px;
  height: 1px;
  background: #2c98f0;
  position: absolute;
  top: calc(100% + 2px);
  left: 50%;
  transform: translateX(-50%);
  transition: all ease 0.2s;
}
.sidebar__list__item:hover::after {
  width: 120%;
}
.sidebar__copyright {
  padding: 0 20px;
  margin-bottom: 30px;
  color: rgba(0, 0, 0, 0.5);
  text-align: center;
  font-size: 12px;
  line-height: 2;
}
.sidebar__copyright > span {
  color: #2c98f0;
}
```

_Listing: Sidebar with slide-in transition and animated underline on navigation links._

The hamburger toggle uses a small JavaScript snippet to toggle a CSS class:

```html
<script>
  const hamburger = document.getElementById("hamburger");
  hamburger.addEventListener("click", () => {
    hamburger.classList.toggle("sidebar__hamburger__translate");
  });
</script>
```

_Listing: JavaScript sidebar toggle using `classList.toggle()`._

### Step 9: Responsive Design

Media queries at `min-width: 768px` adapt the layout for tablet and desktop screens:

```css
/* about.css */
@media screen and (min-width: 768px) {
  .about__skills {
    display: flex;
    justify-content: space-between;
    gap: 30px;
  }
  .about__box {
    flex-grow: 1;
  }
}

/* skills.css */
@media screen and (min-width: 768px) {
  .skill__box {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 30px;
  }
}

/* sidebar.css */
@media screen and (min-width: 768px) {
  body {
    margin-left: 300px;
  }
  .sidebar__hamburger {
    display: none;
  }
  .sidebar__content {
    left: 0 !important;
    transform: unset !important; /*edge case for mobile to desktop mode switch, while sidebar visible*/
  }
}
```

_Listing: Mobile-first responsive enhancements. The about section switches to Flexbox, skills to a two-column Grid, and the sidebar becomes permanently visible on larger screens._
