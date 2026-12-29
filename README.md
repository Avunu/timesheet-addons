<!-- odoo-nix:begin header -->

<div align="center">

<img src="hr_timesheet_time_control_systray/static/description/icon.svg" width="80" alt="">

# Avunu timesheet addons

The running timesheet timer, on every Odoo screen

[![CI](https://github.com/Avunu/timesheet-addons/actions/workflows/ci.yml/badge.svg?branch=18.0)](https://github.com/Avunu/timesheet-addons/actions/workflows/ci.yml)
[![License: AGPL-3](https://img.shields.io/badge/license-AGPL--3-blue)](LICENSE)
[![Odoo 18.0](https://img.shields.io/badge/Odoo-18.0-blue)](https://github.com/odoo/odoo/tree/18.0)
[![Documentation](https://img.shields.io/badge/docs-docs.avunu.net-blue)](https://docs.avunu.net/timesheet-addons/)

</div>

<!-- odoo-nix:end header -->

## Overview

This repository builds on the timer of OCA's `project_timesheet_time_control`, in [OCA/project](https://github.com/OCA/project).

<!-- odoo-nix:begin addons -->

## Addons

### [Timesheet Time Control Systray](hr_timesheet_time_control_systray/README.md)

`hr_timesheet_time_control_systray`

Puts the running timesheet timer in the systray, counting up, on every screen.

<!-- odoo-nix:end addons -->

<!-- odoo-nix:begin installation -->

## Installation

In a project built with [odoo-nix](https://github.com/Avunu/odoo-nix):

```sh
odoo module add Avunu/timesheet-addons 18.0-release
```

Anywhere else, clone the repository and add it to your `addons_path`:

```sh
git clone --branch 18.0-release https://github.com/Avunu/timesheet-addons.git
```

Each addon is also a zip and a wheel on the [releases page](https://github.com/Avunu/timesheet-addons/releases).

The addons build on others from [OCA/project](https://github.com/OCA/project). Each addon's `__manifest__.py` lists what it needs.

<!-- odoo-nix:end installation -->

<!-- odoo-nix:begin support -->

## Support

- Documentation: [docs.avunu.net/timesheet-addons/](https://docs.avunu.net/timesheet-addons/)
- Bug reports and questions: [GitHub issues](https://github.com/Avunu/timesheet-addons/issues)
- E-mail: <mail@avu.nu>

<!-- odoo-nix:end support -->

<!-- odoo-nix:begin development -->

## Development

```sh
direnv allow         # or: nix develop --no-pure-eval
devenv up            # PostgreSQL, Odoo and Mailpit
odoo db provision    # a database with every addon here installed
odoo test hr_timesheet_time_control_systray
```

Pull requests go to `18.0`. The managed files, checks and release flow are described in the [standards documentation](https://docs.avunu.net/odoo-nix/docs/standards/).

<!-- odoo-nix:end development -->

<!-- odoo-nix:begin license -->

## License

AGPL-3, Copyright (c) Avunu LLC → [LICENSE](LICENSE)

<!-- odoo-nix:end license -->
