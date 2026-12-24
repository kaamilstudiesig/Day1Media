# Day1 Media website

One-page site for Day1 Media, a digital growth agency. Live at https://day1-media.com

Plain HTML and CSS, with no build step. Scroll animations come from [AOS](https://github.com/michalsnik/aos), loaded from a CDN.

## Run it

```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Files

| File | What |
| --- | --- |
| `index.html` | All the page content |
| `style.css` | All the styling |
| `images/` | Logo, favicon and client images |
| `CNAME` | The custom domain. Don't delete it, or the domain stops working |

## Good to know

- **Deploy:** GitHub Pages serves this repo, so a push to `main` updates the live site.
- **Contact form:** goes through [FormSubmit](https://formsubmit.co). To change where enquiries land, edit the form's `action` in `index.html`.
