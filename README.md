# lovebirdcircle.org

Static website for **Lovebird Circle**, a 501(c)(3) nonprofit (EIN 33-4245436).
Served by GitHub Pages at <https://www.lovebirdcircle.org> from the `main` branch.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Homepage — vision, guiding principles, developing missions, status, contact |
| `donate.html` | Donation page — PayPal hosted button, IRS exemption letter |
| `TaxExemptionLetter_Lovebirdcircleinc.pdf` | IRS 501(c)(3) determination letter, linked from the donate page |
| `CNAME` | Custom domain for GitHub Pages (`www.lovebirdcircle.org`) |
| `assets/css/`, `assets/sass/` | Compiled CSS and its Sass sources |
| `assets/js/` | jQuery, Poptrox lightbox, template scripts (currently commented out in the HTML) |
| `assets/webfonts/` | Font Awesome plus the custom `antropos` face |
| `images/` | Background, favicon, and the `fulls/` + `thumbs/` gallery pairs |

## Making changes

There is no build step — edit the HTML and push to `main`, and GitHub Pages redeploys.

CSS is the one exception. `assets/css/main.css` is **compiled output** from
`assets/sass/main.scss`; edit the Sass and recompile rather than patching the CSS
directly, or the next compile will overwrite your change.

```bash
sass assets/sass/main.scss assets/css/main.css --style compressed
```

Gallery images come in pairs: a thumbnail in `images/thumbs/` and the full-size
version at the same filename in `images/fulls/`. Add both, or the lightbox breaks.

## Notes

The PayPal client ID and hosted button ID are embedded in the HTML. These are
publishable client-side identifiers, not secrets, but they are live — changing
them points donations somewhere else.

Never commit exported contact data to this repo. It is public. `.gitignore`
excludes `*.csv` as a safeguard; the Apple Contacts export scripts live outside
this repo in `~/repos/contacts-export`.

## Credits

Built on [Strata](https://html5up.net/strata) by HTML5 UP (@ajlkn), used under the
[CCA 3.0 license](https://html5up.net/license). The original template readme is kept at
`assets/STRATA-TEMPLATE-README.txt` and its license at `LICENSE.txt`.
