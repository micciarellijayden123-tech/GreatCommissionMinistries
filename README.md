# Great Commission Ministries — Website

A single-page site built around Matthew 28:19–20, with three downloadable
discipleship guides and a prayer request form.

## Folder structure

```
GreatCommissionMinisties2819/
├── index.html
├── README.md
├── logo-emblem.png          (your logo — add if missing)
├── favicon-32.png           (optional)
├── favicon-180.png          (optional)
└── resources/
    ├── how-to-make-disciples.pdf
    ├── how-to-obey-gods-word.pdf
    └── how-to-teach-gods-word.pdf
```

Keep `index.html` and the `resources/` folder together — the download
buttons use paths like `resources/how-to-make-disciples.pdf`.

## Prayer requests → your email

The prayer form sends submissions to **GreatCommissionMinistries@gmail.com**
using [FormSubmit](https://formsubmit.co) (free, no account required).

### One-time setup (important)

1. Open your live website (or run it locally and submit a test prayer request).
2. Check **GreatCommissionMinistries@gmail.com** for an email from FormSubmit
   titled something like *"Activate Form"*.
3. **Click the activation link** in that email.
4. After that, every prayer request will arrive in your inbox with subject:
   **"New Prayer Request — Great Commission Ministries"**

Each email includes the person's name (if given), email (if given), their
message, and whether they asked for confidentiality.

### If emails stop arriving

- Check your Gmail **Spam** folder.
- Make sure you clicked the FormSubmit activation link.
- Submit another test request after activating.

## Preview locally

1. Open this folder in VS Code or Cursor.
2. Double-click `index.html`, or use the **Live Server** extension and click
   "Go Live" for auto-reload while you edit.

## Deploying

This is a static site — no build step. Upload the whole folder to any static
host:

- [Netlify](https://netlify.com) — drag and drop the folder
- [GitHub Pages](https://pages.github.com)
- [Cloudflare Pages](https://pages.cloudflare.com)

After deploying, do the FormSubmit activation step above using your live URL.

## Editing

Everything — layout, colors, copy — lives in `index.html`:

- `:root { ... }` — all colors as CSS variables
- Sections: nav → hero → verse → commission → resources → prayer & contact → footer
- Contact email: `GreatCommissionMinistries@gmail.com`
- Phone: `066 500 3603`
