# Rooms join page (GitHub Pages)

Static join page for room codes.

## How it works
- `index.html` reads a room code from `/join/ABCD-1234` or `?code=ABCD-1234`.
- It shows the code and tries to open `rooms://join/ABCD-1234`.
- `404.html` makes `/join/<CODE>` links work on GitHub Pages (project pages).

## Publish on GitHub Pages
1. Create a GitHub repo (e.g. `mineded-join`).
2. Put these files in the repo root and push to `main`.
3. In GitHub: Settings -> Pages -> Deploy from branch -> `main` / `/ (root)`.
4. Your link will look like:
   `https://<username>.github.io/<repo>/join/ABCD-1234`

## Use your own domain later
- Add a custom domain in GitHub Pages settings (CNAME) or host the same files anywhere.
- Update `SHARE_PREFIX` in `mineded-fs/crates/lc-p2p/src/code.rs` to your real URL.

## Note
A web link only works if the address is actually hosted. Source code alone does not create a domain.
# MineDed Rooms join page (GitHub Pages)

Static join page for room codes.

## How it works
- `index.html` reads a room code from `/join/ABCD-1234` or `?code=ABCD-1234`.
- It shows the code and tries to open `mineded://join/ABCD-1234`.
- `404.html` makes `/join/<CODE>` links work on GitHub Pages (project pages).

## Publish on GitHub Pages
1. Create a GitHub repo (e.g. `mineded-join`).
2. Put these files in the repo root and push to `main`.
3. In GitHub: Settings -> Pages -> Deploy from branch -> `main` / `/ (root)`.
4. Your link will look like:
   `https://<username>.github.io/<repo>/join/ABCD-1234`

## Use your own domain later
- Add a custom domain in GitHub Pages settings (CNAME) or host the same files anywhere.
- Update `SHARE_PREFIX` in `mineded-fs/crates/lc-p2p/src/code.rs` to your real URL.

## Note
A web link only works if the address is actually hosted. Source code alone does not create a domain.
