# CTRL

CTRL is a web desktop that runs in your browser and lets apps do complex tasks by simulating a virtual system, with its own file system, permissions and themes. It is built in plain HTML, vanilla JavaScript and CSS, stores everything on your device, and works on phones, tablets and desktops.

CTRL is a collection of features, including apps, themes, permission systems, and styling standards. CTRL acts as a filesystem access layer and gives exactly what the apps need, no more-no less.

## Key features
- CTRL is a **mobile friendly**, **local-first** web system with a **web desktop** packaged as a PWA.
- **Offline mode is opt-in.** Choose "Turn on offline mode?" in CTRL and it saves a copy of itself (about 5 MB) in your browser through a service worker (`sw.js`).
- CTRL's source is available in this repository (see the [LICENSE](LICENSE) file for terms).
- The codebase is plain **HTML, vanilla JavaScript, and CSS**, with no build step and no framework.
- Twelve default apps (the `defAppsList` in `script.js`, with sources in `appdata/`): Store, Files, Settings, Calculator, Text, Music Player, Camera, Time, Gallery, Browser, Studio and Copilot.
- A store (`CTRL-Store/`) where you can install more applications and themes.
- CTRL is designed for the user. The system focuses on giving a stable environment that a user needs. Maintaining simplicity and efficiency in UI. No flashy effects or extensive animations.

## Run it
CTRL is a static site with no build step. Clone the repo and serve the repository root over HTTP:

```bash
git clone https://github.com/nirholas/CTRL.git
cd CTRL
python3 -m http.server 8000
```

Then open `http://localhost:8000`. A plain `file://` open will not work, because the service worker and the app store need an HTTP origin.

The hosted copy is at [http://ctrl.best](http://ctrl.best). `https://ctrl.best` currently fails its certificate check (GitHub has not issued a certificate for the custom domain), so use the `http://` address or run it locally. The Store app fetches its catalog from `https://ctrl.best/CTRL-Store/db/v2.json` (see `appdata/store.html`), so it cannot list apps until that certificate is in place.

If you are on mobile, CTRL Mobile Mode works well as a PWA. See [Access CTRL](docs/get-started/access-ctrl.md) for how to install it as an app.

# Resources

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/CTRL?style=flat&logo=github)](https://github.com/nirholas/CTRL/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/CTRL?style=flat)](https://github.com/nirholas/CTRL/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/CTRL/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/CTRL/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->

- Read the documentation and help in [`docs/`](docs/README.md).

## Making CTRL Apps
Web development has never been this powerful. Find out more about CTRL app development. Here are some resources to help you do it:
- [Documentation](docs/README.md)
- [Publish to the CTRL Store](docs/how-to/publish-to-ctrl-store.md)

## Let's Connect! 
Follow [nich on X](https://x.com/nichxbt) to help develop CTRL and be a part of developing CTRL. 


## Documentation

Documentation site: **[http://ctrl.best/docs/](http://ctrl.best/docs/)**

- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/CTRL&type=Date)](https://www.star-history.com/#nirholas/CTRL&Date)

<!-- three.ws:growth -->
## Support the project

If CTRL saves you time, **[star it on GitHub](https://github.com/nirholas/CTRL)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=CTRL%3A%20Web%20system%20designed%20for%20any%20modern%20device%20with%20a%20browser&url=https%3A%2F%2Fgithub.com%2Fnirholas%2FCTRL) · [Share on Bluesky](https://bsky.app/intent/compose?text=CTRL%3A%20Web%20system%20designed%20for%20any%20modern%20device%20with%20a%20browser%20https%3A%2F%2Fgithub.com%2Fnirholas%2FCTRL) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2FCTRL) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2FCTRL&t=CTRL%3A%20Web%20system%20designed%20for%20any%20modern%20device%20with%20a%20browser) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2FCTRL&title=CTRL%3A%20Web%20system%20designed%20for%20any%20modern%20device%20with%20a%20browser)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/CTRL` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/CTRL/issues) or [start a discussion](https://github.com/nirholas/CTRL/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/CTRL)](https://github.com/nirholas/CTRL/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
