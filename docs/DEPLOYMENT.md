# Deployment

The website is static: a slim Caddy container serves `public/` over internal
HTTP, and a reverse proxy in front of it terminates HTTPS. It runs on any host
with Git, Docker Compose and such a proxy.

This guide is independent of the server. What is specific to the servers of
Aureka Systems is documented in their internal infrastructure repository.

## Files

- `compose.yaml`: website stack with `caddy:2.11.4-alpine`, read-only mounts
  for `public/` and `deploy/Caddyfile`, healthcheck. No host port.
- `compose.override.yaml`: connects the container to the reverse proxy through
  the external Docker network `edge`, with the alias `aureka-website`.
- `deploy/Caddyfile`: internal file server on port 80 with security and cache
  headers; `/impressum` also serves `impressum.html`.
- `.github/workflows/release.yml`: publishes each GitHub release to the branch
  `release`.

## 1. Check out the site

The branch `release` holds the latest published release. The repository is
public, so the server needs no key:

```bash
git clone --branch release https://github.com/aureka-systems/aureka.at.git
cd aureka.at
```

## 2. Start the container

`compose.override.yaml` expects the Docker network `edge`, which the reverse
proxy must join as well. If the proxy uses another network, change the name in
the override file. Create the network if it does not exist yet:

```bash
docker network create edge
```

Check and start the stack:

```bash
docker compose config --quiet
docker compose pull
docker compose run --rm --no-deps website caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
docker compose up -d
docker compose ps
```

Compose loads `compose.yaml` and `compose.override.yaml` together by default.
When passing files with `-f`, name both.

## 3. Reverse proxy and DNS

The proxy forwards `aureka.at` to `http://aureka-website:80` and redirects
`www.aureka.at` to it. With Caddy as the proxy:

```caddyfile
aureka.at {
	reverse_proxy aureka-website:80
}

www.aureka.at {
	redir https://aureka.at{uri} permanent
}
```

Point the A and AAAA records of `aureka.at` and `www.aureka.at` to the server.
Caddy then obtains the certificates itself.

## 4. Verify

```bash
curl -I http://aureka.at/
curl -I https://aureka.at/
curl -I https://www.aureka.at/
curl -I https://aureka.at/impressum
curl -I https://aureka.at/assets/style.css
```

Expected with Caddy as the proxy: HTTP → HTTPS (308), `www` →
`https://aureka.at/` (301), otherwise HTTP 200.

## Releases

Only published GitHub releases go live; merging to `main` does not deploy.

1. Merge the changes to `main`.
2. Publish a release on GitHub with a new tag on `main`, e.g. `v1.4.0`
   (letters, digits, `.`, `_`, `-`). Pre-releases are not deployed.
3. The workflow `Release` (`.github/workflows/release.yml`) commits the tagged
   files to the branch `release`, with `__SITE_VERSION__` replaced by the tag
   in every HTML and CSS file: in the footer, as a link to the release on
   GitHub, and in asset URLs (`style.css?v=<tag>`). Each release commit has the
   previous one as a parent, so the branch only ever fast-forwards.
   The workflow creates it through the GitHub API, so GitHub signs it.
4. The server pulls `release`:

   ```bash
   git pull --ff-only
   ```

   The container serves `public/` straight from the checkout, so the release is
   live right after the pull. Run the pull regularly, for example with a systemd
   timer, to deploy releases automatically. GitHub needs neither access to the
   server nor secrets.

A pull does not apply changes to `compose*.yaml` or `deploy/Caddyfile`.
Recreate the container after them:

```bash
docker compose up -d --force-recreate website
```

(The admin API of the website's Caddy is disabled, hence recreate instead of
reload.)

## Caching

Asset URLs with `?v=` never change and are cached for a year as `immutable`; a
new release changes the URL. Everything else, the pages included, is sent with
`Cache-Control: no-cache`, so browsers revalidate it on each use
(`deploy/Caddyfile`). Add `?v=__SITE_VERSION__` to every new asset reference in
HTML or CSS; the workflow `Check` makes sure each page loads its stylesheet
that way.

## Rollback

Run the workflow `Release` manually (Actions → Release → Run workflow) with the
tag of the last good release. It puts that release's files on top of `release`,
and the next pull deploys them.
