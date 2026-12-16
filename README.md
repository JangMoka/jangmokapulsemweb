# Pulsem — Website & Cleaning Laptop

A one-page landing site for **Pulsem**, a small service business offering two things:

- **Website development** — new websites for individuals and small businesses.
- **Laptop cleaning & maintenance** — internal cleaning and servicing so laptops run cooler and faster.

The site is written in Indonesian and aims to turn visitors into WhatsApp inquiries.

## Page sections

| Anchor        | Section                                              |
| ------------- | ---------------------------------------------------- |
| `#top`        | Hero introducing both services                       |
| `#layanan`    | Services overview (website + laptop cleaning)        |
| `#proses`     | Step-by-step work process                            |
| `#harga`      | Transparent pricing packages                         |
| `#testimoni`  | Customer testimonials                                |
| `#faq`        | Frequently asked questions                           |

The page ends with a call to action that links to WhatsApp (`wa.me/6289525472209`).

## Tech stack

- Plain static HTML in a single file: `index.html`
- Inline CSS, no JavaScript and no build step
- Google Fonts: **Fraunces** (headings) and **Work Sans** (body)

## Running locally

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Deployment

The site is static, so it can be deployed as-is to Vercel or any static host. With Vercel, import the
repository and deploy with the default settings — no framework preset or build command is required.

## Editing content

All copy, prices, and contact details live in `index.html`. To change the WhatsApp number, search for
`wa.me/` and update every link.
