# Project notes

- Static one-page resume site for Andrii Dutchak, in English. Live at https://dutchak.site on GitHub Pages.
- GitHub Pages serves the `new-site` branch: every push to it changes the live site. Work on another branch first.
- No build step or framework. All markup, styles and script are in `index.html`; images are in `img/`, fonts in `fonts/`.
- The page presents a web developer and system administrator. Order: first screen, projects, stack, servers, experience, education, contact. Design skills stay one line at the bottom.
- Dark theme only. Colors are CSS variables at the top: graphite `--bg`, warm orange `--accent`. The monospace face is for tech stacks only.
- Projects are `.project` articles in `#work`; the bots share the `.bots` block.
- State only facts Andrii has confirmed. No invented dates, employers, metrics or skill percentages.
- Show only his own work. No stock photos presented as portfolio pieces.
- Keep it working at 360px wide.
- Never commit passwords, keys or server addresses.
