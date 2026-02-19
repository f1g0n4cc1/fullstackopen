sequenceDiagram
participant browser
participant server

    Note right of browser: The browser captures the user input from the text field
    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    activate server
    Note left of server: The server pushes the payload into the notes array
    server-->>browser: HTTP status code 302 (Redirect to /notes)
    deactivate server

    Note right of browser: The redirect triggers a full page reload

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: the css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: the JavaScript file
    deactivate server

    Note right of browser: The browser executes the JavaScript code that fetches the JSON from the server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: [{ "content": "New note", "date": "2026-02-19" }, ... ]
    deactivate server

    Note right of browser: The browser executes the callback function that renders the notes
