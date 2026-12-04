# Eco Adventure Grafton

Website for a community-run guided hike to **Manzion Waterfall** in Grafton, Freetown.
It is a plain HTML, CSS and JavaScript site. There is nothing to install and no build step.

## Run it

- **Quickest:** double-click `index.html` to open it in your browser.
- **Better:** serve the folder so saved bookings behave the same on every page.
  From inside this folder run `python3 -m http.server 8000`, then open <http://localhost:8000>.

## Pages

| File | Page | What it does |
| --- | --- | --- |
| `index.html` | Home | Hero, the three experiences, what to bring, safety, community impact |
| `explore.html` | Explore Trail | Hike time, elevation and ratings, plus the interactive trail map with stops and filters |
| `book.html` | Book Now | Pick an experience, date, time slot and party size. Creates a QR pass and lists saved bookings |
| `guide.html` | Book Guide | Choose a local guide and send a booking |
| `about.html` | About | Who runs the trail, where a pass fee goes, FAQ |
| `contact.html` | Contact | Emergency contacts and a message form |

## Folder layout

```
eco-adventure-grafton/
├── index.html
├── explore.html
├── book.html
├── guide.html
├── about.html
├── contact.html
├── css/
│   └── style.css        shared styles, light and dark mode
├── js/
│   ├── common.js        shared settings, bookings storage, QR pass, footer, nav
│   ├── home.js
│   ├── explore.js
│   ├── book.js
│   ├── guide.js
│   ├── about.js
│   └── contact.js
├── images/
│   ├── waterfall.jpg    home page photo
│   └── trail-map.jpg    background of the trail map
└── README.md
```

Every page loads `js/common.js` first, then its own script.
The nav and footer are repeated in each HTML file, so a change to them must be made in all six.

## Things to fill in before going live

These placeholders are still in the site:

| Placeholder | Where to change it |
| --- | --- |
| `[GUIDE NAME]` (3 guides) | `js/common.js`, the `GUIDES` list |
| `[EMAIL ADDRESS]`, `[PHONE NUMBER]`, `[HOTLINE NUMBER]` | `js/common.js`, the `CONTACT` object (used on Contact and in the footer) |
| Emergency numbers on the guide page and the trail page | `guide.html` and `explore.html` (typed directly in the HTML) |
| `[LIVE LEVEL]`, `[LIVE WEATHER]` | `js/explore.js`, the `CONDITIONS` object |

## Other things you can edit

- **Prices, experiences and currency:** `SERVICES` and `CUR` in `js/common.js`. Prices are placeholders until real fees are set.
- **Social links:** `SOCIAL` in `js/common.js`.
- **Trail stops, walking times, difficulty:** `PINS`, `DIFF` and `DT` in `js/explore.js`. Pin positions are in map units (600 × 420) and were not drawn for the satellite picture, so move them to match it.
- **Elevation profile and starting ratings:** `ELEV` and `RATE0` in `js/explore.js`.
- **Fee split shown on the About page:** `SPLIT` in `js/about.js`. These shares are placeholders until the village committee confirms them.
- **Colors and fonts:** the variables at the top of `css/style.css`.
- **Photo and map picture:** replace `images/waterfall.jpg` or `images/trail-map.jpg` with files of the same name.

## How the bookings work

This is a front-end demo. There is no server.

- Bookings, trail progress, ratings and newsletter sign-ups are saved in the visitor's own browser (`localStorage`). Nobody on the team sees them.
- The QR pass is a decorative code made from the booking reference. It is not a scannable ticket.
- The contact form opens the visitor's email app once a real email address is set in `CONTACT`. Until then it offers a Copy message button.
- Taking real bookings or payments needs a backend, such as a booking service, a form service or your own server.
## screenshort
<img width="1349" height="3923" alt="Screenshot 2026-11-30 at 15-15-35 Eco Adventure Grafton" src="https://github.com/user-attachments/assets/90e63c0c-e692-4909-acaa-d9eaa8c839db" />
<img width="1349" height="1724" alt="Screenshot 2026-11-30 at 15-20-22 Eco Adventure Grafton" src="https://github.com/user-attachments/assets/b761e4f3-a80e-4f3f-acb1-1f22571b60b3" />
<img width="1349" height="1579" alt="Screenshot 2026-11-30 at 15-19-47 Eco Adventure Grafton" src="https://github.com/user-attachments/assets/881b48e1-2c04-462d-bea5-1cfbb26b4954" />
<img width="1349" height="1414" alt="Screenshot 2026-11-30 at 15-20-32 Eco Adventure Grafton" src="https://github.com/user-attachments/assets/bba36d95-432c-4ca1-89f7-c27402176bf4" />
<img width="1349" height="1579" alt="Screenshot 2026-11-30 at 15-19-47 Eco Adventure Grafton" src="https://github.com/user-attachments/assets/2e6c711d-d2de-495e-8bff-eef066328a86" />


## Put it online

Upload the whole folder to any static host, such as Netlify, GitHub Pages, Cloudflare Pages or ordinary web hosting.
`index.html` must stay at the top level.

## Notes

- The trail map background is a Google Maps screenshot. Check that Google's terms allow public use, or swap in your own map picture.
- The page fonts load from Google Fonts. Offline, the site falls back to system fonts.
- Works in current versions of Chrome, Edge, Firefox and Safari, on phones and desktops.
