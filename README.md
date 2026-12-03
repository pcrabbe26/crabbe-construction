# Crabbe Construction & Design

The company website. Static pages built from `content/*.json` by `build.js` (Node, no dependencies) and published with GitHub Pages on every push. The pages themselves come from `render.js`.

- **Edit the site:** open `admin/` on the live site (Sveltia CMS). Saving there commits to this repo and the site updates in about a minute.
- **Guide for Phil and Maryia:** `guide.html` (screenshots in `guide/`), linked from the site's footer.
- **Preview locally:** `node build.js _site && python3 -m http.server -d _site 8001`
- **Check the build:** `npm test` (runs `node build.js --test`)

## Search engines

The pages ask search engines not to list them while `url` in `content/site.json` is empty, so this
copy never competes with the old constructioncrabbe.com. When the site moves to its own domain, fill
in `url` (Home page > Website address in the editor). From then on every page gets a canonical link,
the home page tells search engines about the business (name, phone, licence, towns served, services)
and the build writes `sitemap.xml` and `robots.txt`.

## Signing in to the editor

The editor signs in with a GitHub fine-grained access token only (`auth_methods: [token]` in
`admin/config.yml`), so no sign-in server is needed. The token is made on github.com for this one
repository with Contents: Read and write. It never goes into the repo. `guide.html` has the steps.
