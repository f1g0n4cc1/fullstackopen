sequenceDiagram
participant browser
participant server

    Note right of browser: The browser captures the user input from the text field

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    Note right of browser: The browser sends the note as JSON data containing both content and date
    server-->>browser: {"message":"note created"} (Status 201 Created)
    deactivate server

    Note right of browser: The browser stays on the same page and executes the callback function that renders the new note
