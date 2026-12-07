<p align="center">
  <img src="https://raw.githubusercontent.com/GeiserX/qbittorrent-orphaned/main/docs/images/banner.svg" alt="qbittorrent-orphaned" width="900"/>
</p>

<p align="center">
  <a href="https://pypi.org/project/qbittorrent-orphaned/"><img src="https://img.shields.io/pypi/v/qbittorrent-orphaned.svg" alt="PyPI version"/></a>
  <a href="https://github.com/GeiserX/qbittorrent-orphaned/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/GeiserX/qbittorrent-orphaned/tests.yml?label=tests" alt="Tests"/></a>
  <a href="https://github.com/GeiserX/qbittorrent-orphaned/blob/main/LICENSE"><img src="https://img.shields.io/github/license/GeiserX/qbittorrent-orphaned" alt="License"/></a>
  <a href="https://codecov.io/gh/GeiserX/qbittorrent-orphaned"><img src="https://img.shields.io/codecov/c/github/GeiserX/qbittorrent-orphaned.svg" alt="Coverage"/></a>
  <a href="https://owndata.club/projects/jellyfin/"><img src="https://owndata.club/assets/badge/member.svg" alt="Member of OwnDataClub"/></a>
</p>

**qbittorrent-orphaned** is a lightweight utility that identifies *orphaned files* -- files that exist on disk but are **not tracked by any torrent** in your qBittorrent instance. It connects to the qBittorrent Web API v2, walks the directories you configure, cross-references every file against every torrent, and reports what does not belong.

## Features

- One Python file whose only dependency is `requests`.
- Talks to the qBittorrent Web API v2, locally or over the network.
- Groups results by qBittorrent category, with uncategorized torrents under `__UNCATEGORIZED__`.
- Matches paths case-insensitively and prints each orphan with a readable size.
- Skips common metadata files (`.nfo`, `.jpg`, `.srt` and others) and macOS `._` files. Add your own with `IGNORE_SUFFIXES`.
- Filters known non-torrent files, such as transcoded copies, with `EXCLUDE_PATTERNS`.
- Only reports. It never deletes anything.

## Quick start

```bash
pip install qbittorrent-orphaned
QBIT_HOST=http://localhost:8080 QBIT_USER=admin QBIT_PASS=yourpassword \
  CATEGORY_FOLDERS="Films=/mnt/media/films;Shows=/mnt/media/shows" qbittorrent-orphaned
```

Docker and running the script directly are in [Getting started](https://github.com/GeiserX/qbittorrent-orphaned/blob/main/docs/getting-started.md).

## Documentation

- [Getting started](https://github.com/GeiserX/qbittorrent-orphaned/blob/main/docs/getting-started.md): PyPI, running the script directly, Docker
- [Configuration](https://github.com/GeiserX/qbittorrent-orphaned/blob/main/docs/configuration.md): environment variables, the `CATEGORY_FOLDERS` format, patterns that contain commas
- [How it works](https://github.com/GeiserX/qbittorrent-orphaned/blob/main/docs/how-it-works.md): what counts as an orphan, the steps, example output, feature details

## Support this project

**Disclosure.** The links in the list below are affiliate links: if you sign up through them, the maintainer earns a commission at no extra cost to you.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): 20% off your first plan with code `ZETQINFOOMAB`, for a VPS to run qBittorrent and this check side by side.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 of starter credit when you move to a paid plan, to run qBittorrent and this check in one project. The check reads only the folders it can see, so keep the downloads on a Railway volume.
- [RapidSeedbox](https://members.rapidseedbox.com/aff.php?aff=2342): a managed seedbox that runs qBittorrent for you.

See every offer and more ways to support GeiserX at [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) is a self-hosted dashboard that runs passive-income apps on hardware you already have. What it earns depends on your country, ISP and hardware. Its sign-up links are referral links that also support these projects.

A star on GitHub helps other people find the project. You can also back the work on [GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](https://github.com/GeiserX/qbittorrent-orphaned/blob/main/LICENSE)
