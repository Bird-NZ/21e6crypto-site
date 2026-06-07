# 21e6crypto static site

Static GitHub Pages replacement for the Wix-hosted `21e6` site.

## Local preview

```bash
python3 -m http.server 8080
```

Open `http://127.0.0.1:8080`.

## DNS target

Custom domain: `www.21e6crypto.com`

For GitHub Pages:

- `www.21e6crypto.com` CNAME to `Bird-NZ.github.io`
- Apex `21e6crypto.com` A records to GitHub Pages IPs
