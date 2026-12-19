# Link-in-bio template

A one-page link-in-bio site. It’s a single `index.html` file with no build step. Open it in a browser to preview it, and host it anywhere that serves static files (GitHub Pages, Netlify, Cloudflare Pages).

Everything you need to change is in square brackets, like `[Your link]`, or marked with an HTML comment in capitals (`<!-- NAME -->`, `<!-- LINKS -->`). Open `index.html` in any text editor and search for `[` to find them.

## What to edit

**Photo.** Save a portrait in this folder as `profile.jpg`. A tall photo with your face in the upper third works best. With no photo, the header just stays dark and shorter.

**Name.** Near the top of `<body>`, change `Your` and `Name` to your first and last name, and put your full name in `aria-label="..."`. Also change `Your Name` in the `<title>` and `og:title` lines in `<head>`, which is what shows in browser tabs and link previews.

**Tagline.** Replace `[Your title or tagline]` with your job title or one short line.

**About me.** Each `<p>` is one paragraph. Write them in your own voice, add or delete as many as you like. The last line (`class="edu"`) is for training or credentials; delete it if you don’t need it.

**List row.** The `[Services]` row opens to a simple list. Rename it (Services, Menu, Skills) and edit the `<li>` items, or delete that whole `<li><details>…</details></li>` block.

**Links.** Each link row looks like this:

```html
<li><a href="https://example.com/book" target="_blank" rel="noopener">
  <span class="t">[Book a session]</span></a></li>
```

Put the web address in `href` and the button text inside the `<span>`. Copy a row to add a link, delete one to remove it.

**Email.** Replace `you@example.com` after `mailto:` with your address.

**Description.** In `<head>`, `content="Everything in one place."` is the text that shows under your name in link previews. Change it if you want.

## Optional: colors and fonts

Colors live at the top of the `<style>` block under `:root`. `--brass` is the accent used for hover and open rows, `--bg` is the background, `--ink` is the main text. Fonts are Bodoni Moda (the name) and Figtree (everything else), loaded from Google Fonts.

## Good to know

The intro animation waits for the photo to load, so the name never plays over a blank screen. It’s turned off automatically for anyone who has reduced motion switched on in their phone settings.
