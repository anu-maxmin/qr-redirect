# Dynamic QR Code — Self-Hosted on GitHub Pages

A permanent QR code that you can redirect to any URL at any time — for free, forever.

## How It Works

```
[QR Code] → [your GitHub Pages URL] → [your actual destination URL]
                     ↑
             You control this redirect.
             Change it anytime without
             reprinting the QR code.
```

## Setup (5 minutes)

### 1. Create a GitHub repository

- Go to github.com → New repository
- Name it `qr-redirect` (or anything you like)
- Set it to **Public**
- Click **Create repository**

### 2. Upload `index.html`

- Upload the `index.html` file from this folder to your repo
- Open it and change `DESTINATION_URL` to your current link:
  ```js
  var DESTINATION_URL = "https://ussince2018.fun/";
  ```

### 3. Enable GitHub Pages

- Go to **Settings → Pages**
- Under **Source**, select `Deploy from a branch`
- Set branch to `main`, folder to `/ (root)`
- Click **Save**
- Your site will be live at: `https://YOUR-USERNAME.github.io/qr-redirect/`

### 4. Generate your QR code

- Open `dashboard.html` in a browser
- Enter your GitHub Pages URL
- Download the QR code image
- **This QR code is permanent — never reprint it again!**

## Changing the Destination URL

When you want to point the QR code somewhere new:

1. Go to your GitHub repo
2. Click on `index.html` → click the ✏️ pencil icon
3. Change the `DESTINATION_URL` value
4. Click **Commit changes**

The QR code will redirect to the new URL within ~1 minute (GitHub Pages cache).

## Files

| File             | Purpose                                     |
| ---------------- | ------------------------------------------- |
| `index.html`     | The redirect page — hosted on GitHub Pages  |
| `dashboard.html` | QR generator tool — open locally in browser |
| `README.md`      | This file                                   |

## Free Forever

- GitHub Pages is free for public repositories
- No subscriptions, no vendor lock-in
- You own everything
