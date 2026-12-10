# Getting started with CTRL

CTRL is a web desktop that runs in your browser and lets apps do complex tasks by simulating a virtual system. It is plain HTML, vanilla JavaScript and CSS, so there is nothing to install or build.

## Run it locally

```bash
git clone https://github.com/nirholas/CTRL.git
cd CTRL
python3 -m http.server 8000
```

Open `http://localhost:8000`. Any static file server works, but CTRL must be served over HTTP: opening `index.html` as a `file://` URL does not work because the service worker and the Store app need an HTTP origin.

## Use the hosted copy

The hosted copy is at [http://ctrl.best](http://ctrl.best). The `https://` address currently fails its certificate check, so use `http://`. See [Access CTRL](./get-started/access-ctrl.md) for installing it as an app on a phone.

## Turn on offline mode

Offline mode is opt-in. In CTRL, accept "Turn on offline mode?" and it saves a copy of CTRL (about 5 MB) in your browser through a service worker.

## Next steps

- [Examples](./examples.md) has the same steps as copy-paste snippets.
- [Publish to the CTRL Store](./how-to/publish-to-ctrl-store.md) explains how apps reach the Store.
- The [README](https://github.com/nirholas/CTRL#readme) is the complete reference.
- Found a problem? [Open an issue](https://github.com/nirholas/CTRL/issues).
