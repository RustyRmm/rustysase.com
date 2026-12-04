# rustysase.com

The public "coming soon" website for [RustySASE](https://rustysase.com), self-hosted Zero Trust network access from
the makers of [RustyRMM](https://rustyrmm.com). Served by GitHub Pages from the `main` branch.

One static page (`index.html`) plus the logo in `img/`. There is no build step: edit the HTML, push, and Pages
publishes it within a minute. The look follows rustyrmm.com (same colors, light/dark theme and components).

The **Latest preview** version on the page is read in the browser from the public
[RustySASE-Agents](https://github.com/RustyRmm/RustySASE-Agents/releases) repository, including pre-releases.

The site sets no cookies and loads nothing from third parties except that one GitHub API call.

## Preview locally

```sh
python3 -m http.server 8000     # then open http://localhost:8000
```

## Custom domain

To serve it at rustysase.com, point the domain at GitHub Pages (A records `185.199.108.153`, `185.199.109.153`,
`185.199.110.153`, `185.199.111.153`, and `www` as a CNAME to `rustyrmm.github.io`), then add a `CNAME` file
containing `rustysase.com` and enable **Enforce HTTPS** in the repository's Pages settings.
