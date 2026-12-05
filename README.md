# reach.nicojan.com

Nico Jan's digital business card: one static page with WeChat, LINE, Messenger, text, email and Add to Contacts.

## Hosting

- **GitHub Pages**, served from `main` at the repo root. `CNAME` holds the custom domain.
- **DNS:** Cloudflare, `reach CNAME nicojan.github.io`, **DNS only (grey cloud)**. The target must be `nicojan.github.io`, never `nicojan.com`: the apex resolves to the portfolio's Cloudflare Pages project and the card returns 523.
- **HTTPS:** GitHub's certificate, with Enforce HTTPS on.
- It is not on the home-server tunnel, on purpose. Why: `infra-meta/DECISIONS.md` § "`reach.nicojan.com` (digital business card) is GitHub Pages".

## Editing

Edit `index.html` and push to `main`. Pages redeploys in about a minute.

| File | What it is |
|---|---|
| `index.html` | The whole page: markup, CSS and JS inline, with icons in an SVG sprite at the top of `<body>` |
| `nico-jan.vcf` | The Add to Contacts card (vCard 3.0, CRLF line endings) |
| `img/qr-wechat.jpg`, `img/qr-line.jpg` | QR codes, 480 px. They encode `u.wechat.com/kB-mhBKDYSF7Nc6jWTmfqwQ?s=2` and `line.me/ti/p/h7F0569_J2` |
| `img/og.jpg` | Link-preview image, 1200×630 |
| `favicon.png`, `apple-touch-icon.png` | Tab and home-screen icons |

**After replacing a QR image, check that it still scans** before you push. A crop or recompression can break it without anyone noticing.

## Behaviour to keep

- **Inside WeChat's browser** (user agent contains `MicroMessenger`), outside links, `sms:`/`mailto:` and downloads are blocked. There, LINE opens its QR pop-up instead of the link, Add to Contacts is hidden, and the Messenger / Text / Email rows copy their value and show a toast.
- **On desktop** (wide screen with a mouse), both QR codes show inline next to the list.
- **Chinese is Traditional, with Taiwan wording** (e.g. 電子郵件, 簡訊, 加入通訊錄). This was the operator's decision on 2026-12-05.
- Verified on a real phone, in Safari and inside WeChat, on 2026-12-05 (`8ae3499`).
