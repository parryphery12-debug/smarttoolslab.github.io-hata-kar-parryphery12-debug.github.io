# Link Page (Linktree jesa, GitHub Pages par 100% free)

## Deploy karne ke steps

1. GitHub par login karein aur **New repository** banayein.
   - Naam: `YOUR-USERNAME.github.io` (to link ban jayega `https://YOUR-USERNAME.github.io`)
   - ya koi bhi naam, jaise `links` (to link hoga `https://YOUR-USERNAME.github.io/links`)
   - Visibility: **Public**
2. **Add file → Upload files** par click karein aur `index.html`, `links.json`, `README.md` upload karke **Commit** karein.
3. Repo ki **Settings → Pages** mein jayen.
   - Source: **Deploy from a branch**
   - Branch: **main** aur folder **/ (root)** select karke **Save** karein.
4. 1-2 minute baad aap ka page live ho jayega.

## Links add / edit karna

Sirf `links.json` ko edit karein (GitHub par file kholein, pencil icon dabayein, save karein):

```json
{ "title": "Mera Link", "url": "https://example.com", "description": "optional", "icon": "🔥", "group": "Main" }
```

- `title` aur `url` zaroori hain.
- `description` optional hai.
- `icon` optional hai (emoji). Na dein to website ka favicon khud lag jata hai.
- `group` optional hai. Same group ke links ek heading ke neeche aate hain.
- `"hidden": true` likhein to link delete kiye baghair chhup jata hai.
- JSON mein har link ke baad comma `,` lagayein, siwaye last link ke.

Links ki koi limit nahi. 8 se zyada links hon to search box khud aa jata hai.

## Social icons

`socials` mein `type` ki jagah koi bhi naam likhein jo https://simpleicons.org par ho, jaise `github`, `instagram`, `youtube`, `x`, `tiktok`, `whatsapp`, `telegram`, `linkedin`, `facebook`.

## Apna domain (optional)

Settings → Pages → Custom domain mein apna domain likh dein.
