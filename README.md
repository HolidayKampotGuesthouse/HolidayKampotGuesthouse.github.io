# Holiday Kampot Guesthouse website (minimal version)

Two plain HTML pages, no web fonts, no JavaScript, no build step.

- `index.html` – English
- `km.html` – Khmer (ខ្មែរ)
- "Things to do in Kampot" section on both pages: 29 places from the "Recommendation by HOLIDAY" Google Maps list, grouped Coffee / Food / See & do, each with Map (and Facebook / TikTok where the note has them). Links open in a new tab.
- Booking section has an "Open in Google Maps" button for the guesthouse.
- `img/` – small WebP photos, logo and icons

Upload the whole folder to any static host (for example GitHub Pages). To change a price, edit `$15` / `$20` in both HTML files.

Page weight (English, everything loaded): about 192 KB over the wire in 10 requests (photos are 186 KB of that). First screen: about 70 KB. The 29-place section adds about 6 KB compressed and no images.
