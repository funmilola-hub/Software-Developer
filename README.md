# Student Portfolio — beginner edition

A small, responsive personal portfolio made with plain HTML, CSS, and JavaScript. It uses no framework, paid service, or backend. The example project cards are explicitly starter ideas, not claims that these projects have already been completed. No experience, school, personal name, or contact details have been invented.

## See it on your computer

1. Download or open this folder on your computer.
2. Double-click `index.html` to open it in a modern web browser. You can also right-click the file and choose your browser.
3. To see the mobile layout, make the browser window narrow or use the browser's device toolbar.

If your browser blocks anything while opening a local file, you can run a simple server from this folder with Python:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Stop the server with `Ctrl+C` in the terminal.

## How it is built

- `index.html` contains the sections, text, links, sample project cards, and form fields. The navigation links jump to sections on the same page.
- `styles.css` controls colors, spacing, typography, illustrations, and layout. Media queries rearrange the page for smaller phone screens.
- `script.js` opens and closes the phone navigation menu. It also demonstrates form validation and a confirmation message, but does not transmit or store anything.

The only external dependency is Google Fonts; if the computer is offline, the page falls back to system fonts. The code itself works without installing packages.

## Edit it later

1. Open the folder in a text editor such as VS Code, or use any plain-text code editor.
2. In `index.html`, replace the general first-person copy with details you choose to share. Add a real name, school, experience, or contact channel only if it is accurate and you want it public.
3. Update the Skills section as your abilities develop. Keep the beginner labels until you feel they no longer describe your level.
4. Replace each sample project idea with a real project you have built. Update its title, description, and technology tags. Remove the “Beginner idea” tags and the sample-project note only after replacing the ideas with accurate work. Add links only when you have working public project or source-code URLs.
5. To change colors, edit the custom properties at the top of `styles.css` (for example `--red`, `--ink`, and `--paper`). To adjust spacing or mobile layouts, search lower in that file for the relevant section or `@media` rule.
6. Save the file and refresh the browser to see the changes.

### Making the form actually send messages

The current form is a visual/demo form only; its submit handler prevents sending and no details are uploaded. To receive messages, you would need to connect a form backend or a form-handling service, update the form to use its endpoint, and review that provider's privacy and pricing terms. Do not add personal contact information or connect a service unless you choose to.


## Dark mode

Use the **Dark mode** button in the navigation to switch themes. The choice is saved in your browser, so it stays selected when you revisit the page. On a first visit, the page follows your device's light/dark preference. To change the dark palette, edit the `body.dark-mode` colors near the bottom of `styles.css`; the toggle's saved preference and accessible labels are handled in `script.js`.
