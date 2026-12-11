# Inba Nest website — how to use it

This is a plain, self-contained website. There's no software to install and
no database — just two things:

- `index.html` — the whole website
- `images/` — a folder where your photos live

To go live, upload both to your domain's hosting (root folder, or wherever
your host expects your site files). Any standard web host works — GoDaddy,
Hostinger, Netlify, cPanel, etc. If you're not sure how, tell your hosting
provider you have a static HTML site and ask where to upload it.

---

## The photo spots on this page

- **Hero** (big photo at the very top) → `images/hero.jpg`
- **Welcome mosaic** (2 photos) → `images/mosaic-1.jpg`, `images/mosaic-2.jpg`
- **Full-width banner** (above Rooms) → `images/banner.jpg`
- **Contact page banner** → `images/contact-hero.jpg`
- **Host photo** → `images/host.jpg`
- **Room cards** (one each) → `images/2bhk-1.jpg`, `images/single-1.jpg`,
  `images/compact-1.jpg`, `images/kitchen-1.jpg`
- **Gallery** (as many as you like) → see the `galleryImages` list

### The easiest way: matching filenames
Just save your photo using the exact filename already listed above into the
`images` folder — it appears automatically, no code editing required.

### Adding more photos than the default slots (mainly for the Gallery)
1. Save the photo into `images`. Recommended:
   - Format: JPG or WEBP
   - Size: around 1600×1200px (landscape) is plenty — no huge files needed
   - Keep each file under ~500KB so the page loads quickly
   - Name it something simple with no spaces, e.g. `2bhk-4.jpg`

2. Open `index.html` in any text editor (Notepad, TextEdit, VS Code, etc.)
   and search for the text: **EDIT ZONE — PHOTOS**
   You'll see clearly labelled lists like this:

   ```
   { src: "images/2bhk-1.jpg", category: "2bhk", caption: "2BHK — Living Area" },
   ```

3. Copy one of those lines, paste it on a new line in the `galleryImages`
   list, and change the filename, category, and caption to match your new
   photo. Save the file. That's it.

**Categories you can use:** `2bhk`, `single`, `compact`, `kitchen`, `common`

---

## Removing a photo

Find its line in the same list and delete the whole line (or put `//` at
the very start of the line to hide it without deleting). You can also
delete the image file from the `images` folder, but that's optional —
if a listed file is missing, the page just shows a neat placeholder instead
of breaking.

---

## Things to personalise before you go live

Search `index.html` for the word `EDIT` — it marks every spot with
placeholder info that's specific to your business:

- WhatsApp number (currently `91XXXXXXXXXX` — replace with your real number,
  country code + number, no spaces, no `+`)
- Phone number and email in the Contact section and footer
- Exact address (Contact section + footer)
- Host name and short bio in the "Meet Your Host" section
- Check-in / check-out times in "Good to know"
- Facebook/Instagram links in the social icons (currently `#`)
- Google Maps embed link (Nearby section) — go to Google Maps, search your
  address, choose Share → Embed a map, and paste that link in place of the
  current one

---

## Notes

- The site is fully responsive (works on phone, tablet, desktop).
- The "WhatsApp Us" and "Message on WhatsApp" buttons open a WhatsApp chat
  directly — no backend or booking system required.
- If a photo you add looks stretched or oddly cropped, it's because the
  gallery and room cards crop images to fit their box (this keeps the grid
  tidy). Prefer photos that are already close to a 4:3 or square crop.
