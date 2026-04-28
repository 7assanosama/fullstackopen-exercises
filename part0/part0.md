# Full Stack Open - Part 0 Solutions

## 0.4 New note (Traditional app)

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User types a note and clicks Save

    browser->>server: POST /new_note
    server-->>browser: Redirect to /notes

    browser->>server: GET /notes
    server-->>browser: HTML document

    browser->>server: GET /main.css
    server-->>browser: CSS file

    browser->>server: GET /main.js
    server-->>browser: JavaScript file

    browser->>server: GET /data.json
    server-->>browser: Updated notes JSON

    Note right of browser: Page reloads and displays updated notes
```

## 0.5 Single Page App (SPA load)

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET /spa
    server-->>browser: HTML document

    browser->>server: GET /spa.js
    server-->>browser: JavaScript file

    browser->>server: GET /data.json
    server-->>browser: JSON data (notes)

    Note right of browser: JavaScript renders notes without page reload
```
## 0.6 New note in SPA

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a note and clicks Save

    browser->>server: POST /new_note_spa
    server-->>browser: 201 Created (JSON response)

    Note right of browser: JavaScript updates the UI instantly without reloading the page
```
