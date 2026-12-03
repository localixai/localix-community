<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
    <img src="assets/logo-light.svg" width="72" height="72" alt="Localix Community">
  </picture>
</p>

<h1 align="center">Localix Community</h1>

> [!IMPORTANT]
> **This list is archived.** It listed plugins and mini apps for [Localix Studio](https://github.com/localixai/localix-studio), which is archived too; that work goes on in [Localix Code](https://github.com/localixai/localix-code) ([code.localix.ai](https://code.localix.ai)). The repository stays here read-only and takes no new entries.

<p align="center">
  <strong>Mini apps and plugins that people publish in their own repositories, listed for Localix and Claude Code</strong>
</p>

<p align="center">
  <a href="https://github.com/localixai/localix-community/actions/workflows/validate.yml"><img src="https://github.com/localixai/localix-community/actions/workflows/validate.yml/badge.svg?branch=main" alt="CI status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-black" alt="MIT License"></a>
  <a href="https://buymeacoffee.com/localix"><img src="https://img.shields.io/badge/Buy%20us%20a%20coffee-black?logo=buymeacoffee&logoColor=white" alt="Buy us a coffee"></a>
</p>

<p align="center">
  <a href="#using-it">Using it</a> ·
  <a href="#what-localix-vouches-for">What Localix vouches for</a> ·
  <a href="#adding-yours">Adding yours</a> ·
  <a href="#reporting-a-problem">Reporting a problem</a> ·
  <a href="https://github.com/localixai/localix-studio">Localix Studio</a>
</p>

This repository holds no code. It is two lists:

| File                                 | Lists     | Each entry names                                                            |
| ------------------------------------ | --------- | --------------------------------------------------------------------------- |
| `.localix-mini-app/marketplace.json` | Mini apps | The author's own marketplace: a GitHub repository's release, or an address. |
| `.claude-plugin/marketplace.json`    | Plugins   | The repository the plugin lives in, as a Claude Code marketplace does.      |

Both have the shape of a Claude Code `marketplace.json`: a `name`, an `owner`, `metadata`, and
entries with a `name`, a `description` and a `source`. Each change to the mini app list is released,
signed, as `mini-app-marketplace.json`: that release is what Localix reads.

## Using it

**Localix** lists it from the start: open the Store, and the apps and plugins here show under
**Localix Community**.

**Claude Code** reads its plugins:

```bash
claude plugin marketplace add localixai/localix-community
claude plugin install <plugin>@localix-community
```

## What Localix vouches for

Nothing here. Every entry is its author's, and Localix treats it that way:

- Installing asks first, and says the publisher is not verified.
- A mini app is read from its author's marketplace, which says what it is. That marketplace's
  signature decides how it updates: **Signed** apps update on their own, **Not signed** apps update
  when you choose **Update**, and an app whose **Signature changed** installs or updates nothing.
- A mini app is known as `<name>@localix-community`, never as one of Localix's own
  (`<name>@localix`), and updates only from the marketplace it was installed from.
- Nothing here is featured, installed on its own or suggested: Localix takes no curation from this
  list.

What the list says about an entry (its description, category, homepage) fills in only what the
author's own marketplace leaves out.

## Adding yours

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: publish the app from its own repository, then open
a pull request that adds one entry.

## Reporting a problem

Open an issue naming the entry. An entry that misleads, harms people or no longer resolves is
removed.

## Support

Localix is made by a small lab without investors. If what we make saves you time, you can [buy us a coffee](https://buymeacoffee.com/localix).

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md): one entry per pull request. [AGENTS.md](AGENTS.md) is the guide for agents.

## License

MIT, [LICENSE](LICENSE).
