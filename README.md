# Arabista Coffee Website

The website of Arabista, an Algerian coffee brand. It presents the capsules, ground coffee, whole beans and custom roasts.

## Features

- Product pages for the full range
- English, French and Arabic, with right-to-left layout for Arabic
- Contact details and social media links
- Order page for the team, protected by a password

## Built with

Plain HTML, CSS and JavaScript, with no framework and no build step. It is hosted on Cloudflare Workers, and the order page uses a Google Apps Script backend.

## Run it

You need Node.js.

```bash
git clone https://github.com/yvuuus/arabista_website.git
cd arabista_website
npx wrangler dev
```

## Deploy

```bash
npx wrangler deploy
```

## Files

```
public/
├── index.html           public website, with its styles, script and translations
├── teamarabista.html    team order page
└── *.png, *.jpg, *.jpe  product photos
wrangler.json            Cloudflare settings
```

To change the text, edit the translations in the script at the end of `public/index.html`. Update all three languages.

## Rights

The Arabista name, logo and product photos belong to Arabista.
