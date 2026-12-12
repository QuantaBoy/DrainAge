# Deploying DRAIN OUT

## Current setup: free, always on, no server

- **GitHub Actions** (`.github/workflows/snapshot.yml`) runs the flood engine on a
  schedule and publishes its answers on **GitHub Pages** (https://quantaboy.github.io/DrainAge):
  the live forecast and every what-if storm, the elevation layer, streets and waterways,
  and the water depth on every road for each storm, drain condition and departure time.
- **Vercel** (`vercel.json`, `main.py`) serves the pages and the light requests (rain,
  weather, geocoding, drains), runs the safe-route search on the published road depths,
  and sends the heavy requests to GitHub Pages (`app/snapshot.py`).
- The schedule asks for every 30 minutes, but GitHub's free scheduler skips most of those:
  gaps of 11 to 17 hours were seen in December 2026. For a forecast that stays current, have an
  outside timer (cron-job.org, free) start the workflow:
  `POST https://api.github.com/repos/QuantaBoy/DrainAge/actions/workflows/snapshot.yml/dispatches`,
  body `{"ref":"main"}`, with a fine-grained token limited to this repository, Actions: read and write.
- Limits: a live forecast covers 3 hours, and the dashboard marks it out of date after that; it is city-wide at the city centre's
  rain (zone, ward and a picked place do not change it). The first route after a quiet
  spell takes a few seconds while Vercel loads the street graph.
- Redeploy Vercel after code changes: `npx vercel deploy --prod --yes` from the repo root.

The sections below are the older setups, with a live engine.

The site runs in two parts:

| Part | Where | What it serves |
|---|---|---|
| **Pages** | Vercel (`https://<project>.vercel.app`) | The Dashboard, Resources and Technology pages, scripts, styles, ward previews |
| **Engine** | Hugging Face Spaces, Docker (`https://<user>-<space>.hf.space`) | The flood model, routing and every `/data-collection/...` API call |

Vercel forwards `/data-collection/*` and `/resources/ward-map/*` to the engine
(`web/vercel.json`), so the pages call the API on their own address: no CORS, and no
change to the pages' code. The engine cannot run on Vercel itself: it needs about
360 MB of libraries and data (Vercel's limit is 250 MB), minutes to build its model,
a disk cache and a background task.

## 1. Prepare the engine (on this computer)

```sh
python scripts/prepare_space.py --out ../drainout-space --with-pdfs --with-history
```

Drop `--with-pdfs` to leave out the 215 MB of ward PDFs (the ward cards then show the
previews only), and `--with-history` to leave out the historical flood study (the
forecast then shows no flood history).

## 2. Create the Space and push the engine

1. Sign in at https://huggingface.co and create a **new Space**: SDK **Docker**,
   hardware **CPU basic (free)**, visibility **Public**.
2. In the Space's **Settings → Variables and secrets**, add the secret
   `OPENWEATHER_API_KEY` (the weather map tiles need it).
3. Push the folder from step 1 (Git LFS carries the large files):

```sh
cd ../drainout-space
git init
git lfs install
git remote add origin https://huggingface.co/spaces/<user>/<space>
git add .
git commit -m "DRAIN OUT flood engine"
git push -u origin main        # password: a Hugging Face access token with write access
```

The first build installs the libraries and builds the city model inside the image
(about 10-20 minutes). When the Space shows **Running**, open
`https://<user>-<space>.hf.space/data-collection/engine`: it should return JSON.

## 3. Build the pages for Vercel

```sh
python scripts/build_frontend.py --engine https://<user>-<space>.hf.space
```

This writes `web/`: three HTML pages, the static files and `vercel.json`.

## 4. Deploy the pages to Vercel

```sh
npx vercel login
npx vercel deploy web --prod
```

Accept the defaults (no build command, output is the folder itself). Vercel prints the
address, e.g. `https://drainout.vercel.app`.

## Updating

- **Pages changed:** run step 3 again, then `npx vercel deploy web --prod`.
- **Model or API changed:** run step 1 again into the same folder, then commit and push
  it (step 2.3); the Space rebuilds.

## Limits to know

- A free Space **sleeps after 48 hours without visitors**. The first visit after that
  wakes it, which takes a few minutes; the Dashboard shows its loading card meanwhile.
- The live
  forecast and the preset storms are computed ahead and answer at once; a new what-if
  storm takes about 15-25 s the first time.
- Phones share GPS only on HTTPS: both addresses are HTTPS, so "Use my location" works.

## Engine on Oracle Cloud (always on, free)

Oracle's Always Free tier gives a server that never sleeps, with far more memory than
the engine needs. The pages stay on Vercel; only the engine moves.

**Create the server (once, in the browser)**

1. Sign up at https://www.oracle.com/cloud/free/ (a card is asked for identity; the
   Always Free resources are not charged).
2. Compute → Instances → **Create instance**. Image: **Ubuntu 24.04**. Shape:
   **Ampere VM.Standard.A1.Flex**, 2 OCPU, 12 GB memory. If it says "out of capacity",
   try another availability domain or try later.
3. Under **Add SSH keys**, download the private key (save it as `oracle.key`).
4. After it starts, copy its **Public IP address**.
5. Open the instance's subnet → its **Security List** → **Add Ingress Rule**: source
   `0.0.0.0/0`, TCP, destination ports `80,443`.

**Send the engine to it (on this computer, PowerShell)**

```sh
python scripts/prepare_space.py --out ..\drainout-space --with-pdfs --with-history
tar -czf ..\drainout-space.tgz -C ..\drainout-space .
scp -i oracle.key ..\drainout-space.tgz ubuntu@<IP>:~
ssh -i oracle.key ubuntu@<IP>
```

**Start it (on the server, in that SSH window)**

```sh
mkdir -p engine && tar -xzf drainout-space.tgz -C engine && cd engine
OPENWEATHER_API_KEY=<your key> sh oracle_setup.sh
```

The first build takes several minutes. At the end it prints the engine's address,
`https://<ip-with-dashes>.sslip.io` (free HTTPS, no domain needed).

**Point the pages at it (on this computer)**

```sh
python scripts/build_frontend.py --engine https://<ip-with-dashes>.sslip.io
npx -y vercel deploy web --prod --yes
```

To update the engine later, repeat "Send" and "Start".

## Running the engine from this computer (current setup)

Hugging Face now charges for Docker Spaces, and Render's free plan (512 MB) is too small
for the engine (about 0.7 GB idle). Until the engine has a
paid host, it runs on this computer behind a free Cloudflare quick tunnel:

```sh
C:\Users\quant\anaconda3\envs\End-to-End\python.exe scripts/go_live.py
```

It starts the engine, opens the tunnel, rebuilds `web/` for the tunnel's address and
deploys it to Vercel. The site works while the command runs and the computer is awake.
`cloudflared.exe` is expected in `%USERPROFILE%\bin`.
