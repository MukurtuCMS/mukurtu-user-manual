---
tags:
    - infrastructure
---

# System Requirements

For the most up-to-date system requirements, please refer to the Drupal 11 [Drupal system requirements](https://www.drupal.org/docs/getting-started/system-requirements/overview#s-drupal-11-and-drupal-cms). We strongly recommend experience installing and maintaining Drupal servers.

Full documentation is also available at [https://github.com/MukurtuCMS/Mukurtu-CMS](https://github.com/MukurtuCMS/Mukurtu-CMS). 

## You will need:

A web server that supports PHP such as Apache or Nginx.

If using Apache make sure that: 

- The `mod_rewrite` module is enabled.
- You have the ability to use local `.htaccess` files. 
- `PHP-FPM` OR `mod_php` is installed.

If using Nginx make sure that:

- `PHP-FPM` is installed.
- Create nginx config for Drupal and PHP.

PHP 8.4 or later is required.

!!! tip
    For most Mukurtu sites to run properly, the PHP memory_limit must be set to a minimum of 196 MB. For larger sites, 256 MB is recommended. The max_execution_time should be set to a minimum of 90 or 120 seconds.

A database server using the `utf8mb4` character set and `utf8mb4_general_ci` collation such as:

- [MySQL](https://www.mysql.com/) 8.0 or later.
- [MariaDB](https://mariadb.org/) 10.6 or later.

Private files correctly configured outside the webroot and referenced in `web/sites/default/settings.php`.

`$settings['enable_html5_validation'] = FALSE;` in `web/sites/default/settings.php`, so forms show Mukurtu's error messages instead of the browser's. Drupal 12 makes this the default.

A system cron job that runs `drush cron`.

Recommended media tools:

- `poppler-utils` (`pdftotext` and `pdftoppm`) are installed for PDF text search and thumbnails.
- `ffmpeg` is installed for video thumbnails.
- PHP's `exec()` is enabled.

To run Mukurtu in a container instead, see [Install Mukurtu with Docker](InstallMukurtuWithDocker.md).
