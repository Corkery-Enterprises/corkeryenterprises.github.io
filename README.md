# corkeryenterprises.com

Static company website for **Corkery Enterprises LLC**, hosted via GitHub Pages.

## Pages
- `index.html` — Company overview and iOS app showcase
- `travel/privacy.html` — World Traveler Privacy Policy (App Store Connect Privacy Policy URL)
- `travel/support.html` — World Traveler Support & FAQ (App Store Connect Support URL)
- `bartender/privacy.html` — Well Versed Bartender Privacy Policy (App Store Connect Privacy Policy URL)
- `bartender/support.html` — Well Versed Bartender Support & FAQ (App Store Connect Support URL)
- `CNAME` — Custom domain binding (`corkeryenterprises.com`)

## Deploying to GitHub Pages
```bash
git init -b main
git add .
git commit -m "Initial Corkery Enterprises LLC website"
git remote add origin git@github.com:Corkery-Enterprises/corkeryenterprises.github.io.git
git push -u origin main
```

Then in GitHub → **Settings → Pages**, verify **Source: Deploy from a branch (`main` / `/root`)**, confirm the custom domain `corkeryenterprises.com`, and check **Enforce HTTPS** once DNS propagates.
