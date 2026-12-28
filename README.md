# BharatWallet Demo

An independent, fictional fintech-style demo website (static HTML/CSS/JS, single page app style).

- Not affiliated with BharatPe, any bank, or any licensed payment/wallet provider.
- All identity, banking and contact details shown are locked sample data — nothing is collected, saved, or sent anywhere.
- No payment page, no real contact links.

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel: "Add New Project" → import the repo.
3. Framework preset: "Other" (static site). No build command needed.
4. Output directory: leave as root (`.`) — `index.html` is already at the project root.
5. Deploy.

## Structure

```
index.html     - the entire site (all pages/routes render client-side via JS)
vercel.json    - static deployment config
```

Images are loaded from Unsplash (hotlinked, Unsplash License) and the font from Google Fonts — both load directly in the visitor's browser, no local assets needed.
