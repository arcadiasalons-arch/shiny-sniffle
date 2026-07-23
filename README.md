# Codes — Offline Authenticator PWA

A dependency-free TOTP authenticator PWA. Secrets are encrypted locally with a password-derived AES-GCM key. The password is never stored.

## Run locally

PWAs and Web Crypto require a secure context. From this directory:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` in a browser. Localhost is treated as a secure context.

## Deploy

Upload this folder unchanged to any static HTTPS host (GitHub Pages, Cloudflare Pages, Netlify, Vercel, or your own HTTPS server).

## Install

- iPhone/iPad: open in Safari → Share → Add to Home Screen.
- Android/desktop Chrome/Edge: use the browser's Install option or the in-app Vault → Install app button when available.

## Important

Keep an encrypted export in a safe place. Losing both the device data and backup means losing the stored TOTP secrets. This app intentionally has no cloud recovery.
