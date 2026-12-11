# craftmadeby-app-redirect

A minimal GitHub Pages repo that redirects **craftmadeby.app** → **https://knitlo.com**

## How it works

The `index.html` uses both `<meta http-equiv="refresh">` and `window.location.replace()` to instantly redirect visitors. The `CNAME` file tells GitHub Pages to serve this repo at `craftmadeby.app`.

## Setup checklist

- [x] `index.html` and `404.html` — redirect pages
- [x] `CNAME` — contains `craftmadeby.app`

## GitHub Pages settings (one-time)

Repo → Settings → Pages:
- **Source**: Deploy from a branch
- **Branch**: main
- **Folder**: / (root)

## GoDaddy DNS for craftmadeby.app

Add these records under Domains → craftmadeby.app → DNS → Manage DNS:

| Type  | Name | Value               |
|-------|------|---------------------|
| A     | @    | 185.199.108.153     |
| A     | @    | 185.199.109.153     |
| A     | @    | 185.199.110.153     |
| A     | @    | 185.199.111.153     |
| CNAME | www  | houssemr.github.io  |
