# CodePilot Local Service

## Installation

From the directory containing the `.deb` file, install the package with:

```bash
sudo apt install "$PWD/codepilot-local-service_0.1_amd64.deb"
```

## Check Usage

After installation, review the available commands:

```bash
codepilot --help
```

## Start CodePilot

After starting the Codex app server as described in the `codepilot --help` output, run:

```bash
codepilot --email <given-email> --password <given-password>
```

## Access From Mobile Device

Log in at:

<https://www.codepilot-mobile.com/app/login>

Use the same credentials to access your Codex session from a browser on any device.

## Uninstallation

To remove the package, run:

```bash
sudo apt remove codepilot-local-service
```
