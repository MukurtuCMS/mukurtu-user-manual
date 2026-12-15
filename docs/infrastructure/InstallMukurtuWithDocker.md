---
tags:
    - infrastructure
---

# Install Mukurtu with Docker

!!! roles "User roles"
    Server administrator

Mukurtu CMS is available as a ready-to-run container image. The image includes Mukurtu, Drupal, PHP, the web server, and the media tools, already set up, so you don't install them on the server yourself. Docker is an officially supported way to install Mukurtu.

## When to use Docker

Docker suits you if you:

- Run your own server or cloud server, such as a DigitalOcean droplet.
- Want a working site without setting up PHP, a web server, and the media tools by hand.
- Want to host several Mukurtu sites on one server.

A regular install (see [System Requirements](SystemRequirements.md)) suits you if your hosting doesn't run containers, or you need to change Mukurtu's code on the server.

## What you need

- A Linux server with Docker Engine and Docker Compose. 4 GB of memory is enough for one site.
- Command line access (SSH) to the server.
- A domain name, and a reverse proxy that provides HTTPS. The examples include one.
- A mail provider, for password resets and notifications.

## How it differs from a regular install

- **Updates arrive as new images.** The code in the image is read-only, so you can't update Drupal or Mukurtu with Composer. To get a fix, you upgrade to a new image. The Mukurtu team aims to publish a new image within 3 business days of a high or critical security advisory.
- **Modules are added differently.** [Install a Module](InstallModule.md) doesn't apply. See "Adding modules and themes" in the container guide.
- **Your content lives outside the container**, in the database and file volumes. Back those up. The examples include backup and restore scripts.

!!! warning
    The container image is a preview. It has passed its automated tests and a full trial on a cloud server, but few sites run it yet. Keep backups.

## Install with Docker

The full instructions, including a quick start, every setting, and steps for a DigitalOcean droplet, are in the container guide on GitHub: [Running Mukurtu CMS in a container](https://github.com/MukurtuCMS/Mukurtu-CMS/blob/main/docs/docker.md).

## Related articles

- [System Requirements](SystemRequirements.md)
- [Install a Module](InstallModule.md)
