NEXORA AI WEBSITE
=================

FILES
-----
index.html   Main website markup
styles.css   Responsive styling, visual effects, and animations
script.js    Mobile navigation, scroll reveals, year, and contact form behavior

RUN THE WEBSITE
---------------
1. Keep all four project files in the same folder.
2. Open index.html directly in a modern web browser.
3. No build step, package installation, or local server is required.

The Google Fonts used by the page load from Google Fonts when an internet
connection is available. The website itself does not depend on them to open.

CONTACT FORM
------------
The form validates its fields in the browser and opens the visitor's default
email application with a pre-filled message to hello@nexora.ai. It does not
send messages to a server. To receive messages without the visitor's email
application, connect the form to a backend or a form-processing service.

CREATE THE ZIP ON WINDOWS
-------------------------
Open PowerShell in the directory that contains the NEXORA-AI folder and run:

Compress-Archive -Path .\NEXORA-AI -DestinationPath .\NEXORA-AI.zip -Force

This creates NEXORA-AI.zip beside the project folder.