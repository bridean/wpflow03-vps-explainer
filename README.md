# Inside a VPS

An interactive 3D explainer of how a Linode virtual private server works. Visitors send requests through a stack of layers, scan ports, stop Nginx, add traffic, resize, reboot and deploy a line of text.

Status: first prototype, December 2026.

Built with Claude Code (within roughly 1 hour): I set the concept, look and requirements and reviewed the result; Claude wrote the code.

## Run it

Open `index.html` in a browser. No install or build step.
You need to be online: p5.js and the fonts load from the web.

## What's inside

Everything is in `index.html`: HTML, CSS and JavaScript. The script is split into 11 numbered sections. The ones to know first:

- **1. Content**: the layer names, colours and wording
- **5. Sound**: the small built-in synth
- **8. Controls**: what each button does
- **10. Drawing with p5.js**: the 3D scene

Loaded from outside:

- p5.js 1.11.10 (jsDelivr)
- Saira and Martian Mono (Google Fonts)

## Good to know

- It is a simulation. It connects to no server, and the port scan touches nothing.
- Traffic limits are invented. The 2 GB and 4 GB plan specs are typical figures, not confirmed.
- Settings and progress are saved with localStorage, in each visitor's own browser.
- A `noindex` tag asks search engines to skip the page. Remove it when you want the page found.
