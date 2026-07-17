# Southern Professional NDT — Website

A static marketing site for **Southern Professional NDT**, a non-destructive
testing sales & connections business serving the Southeast. Design, voice, and
structure are taken directly from the project's Brand Identity Kit.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | **Home** — hero + positioning, What We Do (3-column), partners strip, CTA. |
| `about.html` | **About** — story, why the connected model, three values. |
| `services.html` | **Services** — what we provide, how it works (3 steps), industries served. |
| `partners.html` | **Partners** — Marietta NDT anchor, AI4RVI technology partner, partnership CTA. |
| `contact.html` | **Contact** — inquiry form (composes an email) + direct contact info. |
| `brand-kit.html` | The Brand Identity Kit rendered as an interactive, tabbed reference page. |
| `styles.css` | Shared stylesheet for the five site pages. |

## Design system (from the Brand Identity Kit)

| Token | Hex | Role |
| --- | --- | --- |
| Deep Navy | `#1B2A4A` | Dominant — headers, nav, footers, heroes. |
| Slate Gray | `#4A5568` | Body text, supporting UI. |
| Burnt Gold | `#C9952A` | Accent only — CTAs, highlights, hover, logo mark. |
| Warm White | `#F8F7F4` | Page backgrounds, open space. |
| Light Slate | `#E8ECF0` | Borders, section breaks, inactive states. |

- **Type:** Georgia (serif) for headings and body; Arial Narrow (uppercase,
  letter-spaced) for eyebrows, nav, and labels. Both are system fonts — no web
  font requests.
- **Voice:** plain-spoken, confident, regional-but-professional. Gold is kept
  restrained so it carries weight.

## Running it

No build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
# then visit http://localhost:8000/southern-professional-ndt/
```

## Notes / placeholders to replace before launch

- Contact email (`info@southernprofessionalndt.com`) and phone are placeholders.
- The contact form has no backend; it opens the visitor's email client with the
  message pre-filled. Swap in a form handler (e.g. Formspree, EmailJS, or a
  serverless endpoint) for production.
- The logo is a concept mark from the kit; a final logo is to be designed
  separately.
