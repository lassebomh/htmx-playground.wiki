I've been tinkering on a new version of HTMX Playground. It was intended to overhaul the editor and clean the code, but each time I asked myself "X couldn't possibly work, right?" - it would.

![HTMX Playground V2](https://github.com/lassebomh/htmx-playground/assets/31809070/268757a7-21ec-44ae-9ed2-1d7f110d7e3d)

It'll still need plenty of work before I'll update the website, but here are the biggest changes:

## Python + Django support (WIP)

It always pained me to force people to write JS on the backend, since so many people like HTMX for the _lack_ of JS. This prompted me to look into integrating Python as an alternate template. Thanks to the amazing work of the team behind Pyodide, this works. You can also add a `requirements.txt` file in the project, and it'll install any packages you'd like to use. To my knowledge, there shouldn't be any major differences to coding Python in a regular environment.

When pip worked, I naturally wondered if Django could work as well. Being curious about how far I could take this, I've attempted (and almost succeeded) at getting Django to work, and it only needs some fixes to reloading. It currently uses SQLite as a database, but doesn't persist inside the sandbox or across sessions.

![Django in HTMX Playground](https://github.com/lassebomh/htmx-playground/assets/31809070/31180f9b-34cf-4b5c-bfc6-f1eee504ce26)

## DOM Diff

The DOM Diff panel shows a inline diff editor whenever changes to the DOM occur. 

![DOM Diff](https://github.com/lassebomh/htmx-playground/assets/31809070/7d76a6f5-38a1-4f77-aa91-281d8b01766d)

## Other changes

 - Ace editor replaced with Monaco (mobile fallback planned)
 - Use service workers to intercept requests, instead of PollyJS
 - Sandboxes can be cloned and saved locally into LocalStorage, or as a regular JSON file.
 - A sandbox is a file-tree, allowing them to better mimic real use-cases.
 - Sandbox templates: Different sandboxes can be 'inherited' from, providing different styles of mock web frameworks or even programming languages.

**Notes:**

 - I'll probably end up using a fallback editor, since it just want mobile to allow smaller tweaks & changes, but mostly viewing code and playing around in the sandboxes.

 - Service workers being a requirement is great for making the mock-browser act almost exactly like a real browser. The caveat is that service workers are disabled in Firefox private mode and Brave, if I remember correctly.

## Final remarks

I'm planning on moving the site to a real domain, but keep a fork of the v1 on https://lassebomh.github.io/htmx-playground/