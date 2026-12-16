# T3 Code — One-click model & effort picker

Unofficial experimental custom frontend for [T3 Code](https://t3.codes), built from the current T3 Code web UI with the **one-click model and effort picker** redesign.

- Original feature by **[@Deepusleepy](https://github.com/Deepusleepy)** — source: [`Deepusleepy/t3code` branch `feat/model-picker-redesign`](https://github.com/Deepusleepy/t3code/tree/feat/model-picker-redesign), reviewed at commit [`5b6a4f533`](https://github.com/Deepusleepy/t3code/commit/5b6a4f533fbafa30170047c11916f859eb8a812c).
- This repository is a prebuilt distribution of that frontend, merged onto T3 Code `v0.1.17-nightly.20261214.6235` by [@0xVirlx](https://github.com/0xVirlx). The merge keeps newer upstream accessibility and focus behaviour (`forced-colors`, pop-out window focus handling, `stopShortcutLabel`).

Not affiliated with, endorsed by or maintained by T3 Tools, Inc.

## What you get

- One-column model picker with the provider row at the top.
- Reasoning effort as a slider, with effort bars on model rows.
- Permissions as a tone-coloured slider instead of radio items.
- Picker footer with secondary model options and permissions kept visible.
- Smooth slider dragging, keyboard focus and pop-out window handling.

It changes the web UI only (`apps/web`); the T3 Code desktop app and server stay stock.

## Install

1. Clone this repository:
   ```sh
   git clone https://github.com/0xVirlx/t3code-one-click-picker.git
   ```
2. In T3 Code choose **View → Use Custom Frontend… → Browse…** and select the repository folder (the one containing `index.html`).
3. Choose **Trust and Use** only if you trust the source: a custom frontend has full desktop access, including your conversations and commands.

To go back: **View → Restore Bundled Frontend**, or select another custom frontend folder.

Built for T3 Code desktop Nightly `0.1.17-nightly.20261214.6235`. Other desktop versions may be incompatible.

## Source patch & rebuild

`patches/one-click-picker.patch` contains the complete diff applied on top of upstream T3 Code tag `v0.1.17-nightly.20261214.6235` (`pingdotgg/t3code` commit `71b792f1ae767ed5f8530877761c60fb8f9478f3`).

```sh
git clone --depth 1 --branch v0.1.17-nightly.20261214.6235 https://github.com/pingdotgg/t3code.git
cd t3code
git apply /path/to/patches/one-click-picker.patch
pnpm install --frozen-lockfile
cd apps/web
vp build
```

The built folder is `apps/web/dist` (source maps can be deleted before publishing).

## License

MIT — see [LICENSE](LICENSE). Built application includes third-party components listed in [third-party-licenses.json](third-party-licenses.json).
