# sealant-calc

Self-hosted tubeless tire sealant calculator. Static web form that estimates
how much sealant to add based on rim bead-seat diameter and measured tire
width, served via nginx and reverse-proxied by Traefik.

Method adapted from the [N-1 Bikes sealant calculator][n1] — models the
inflated tire as a torus, then multiplies the inner surface area by a thin
film thickness (default 0.3 mm) to get a coating volume.

## Formula

```
r = W / 2                        # minor radius (half tire width)
R = D / 2 + r                    # major radius (rim radius + half tire width)
A = 4 · π² · R · r               # torus surface area (mm²)
V = A · t                        # volume (mm³), t = film thickness (mm)
V_mL = V / 1000                  # convert to mL
```

Where `D` is the rim bead-seat diameter (mm) and `W` is the measured tire
width (mm). This is equivalent to the spreadsheet formula published with the
N-1 Bikes article.

## Usage

Open the form, pick a rim preset (700c/29" = 622 mm, 650b/27.5" = 584 mm,
26" = 559 mm, or Custom), enter the measured tire width, and read off the
recommended mL / fl oz. The film thickness is adjustable for sensitivity
analysis.

## Deploy

### Standalone (no reverse proxy)

The simplest way to run it — just builds the image and exposes port 8080
on the host:

```sh
docker build -t sealant-calc .
docker run -d --name sealant-calc -p 8080:80 --restart unless-stopped sealant-calc
```

Then browse to <http://localhost:8080>.

### Behind Traefik

The provided example compose file assumes an external Docker network
with a Traefik instance already configured, exposing `web` (:80) and
`web-secure` (:443) entrypoints. The labels reference two cert
resolvers — `stepca` for an internal CA and `le` for Let's Encrypt —
so edit or drop the router blocks to match your setup.

```sh
cp docker-compose.example.yml docker-compose.yml
# edit the hostnames, network name, DNS, and DDNS block to match your environment
docker compose up -d --build
```

`docker-compose.yml` is gitignored since it contains environment-specific
hostnames and paths. Commit changes to `docker-compose.example.yml` when
the shape of the deployment changes.

## Files

- `index.html` — single-page calculator (no build step, no dependencies)
- `nginx.conf` — nginx server block with `/healthz` and basic security headers
- `Dockerfile` — copies the static assets into `nginx:1.27-alpine`
- `docker-compose.example.yml` — template with placeholder hostnames; copy to
  `docker-compose.yml` and edit before deploying

[n1]: https://nminus1bikes.substack.com/p/quit-guessing-how-much-tubeless-sealant
