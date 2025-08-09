# add2wallet-aasa

Static host for `apple-app-site-association` used by Universal Links.

- Output dir: `public`
- AASA path: `/.well-known/apple-app-site-association`
- Served as `application/json`, no redirects.

## Edit
Update `public/.well-known/apple-app-site-association` with your Team ID and Bundle ID(s).

## Deploy (Cloudflare Pages)
Framework: None  
Build command: (leave empty)  
Output directory: `public`