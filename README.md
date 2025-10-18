# My Better Course (WordPress site)

This repository contains a WordPress site installation (core files and wp-content). It's a local/backup copy of a WordPress site.

## Quick overview

- WordPress core files are present in the repository root and `wp-admin/`, `wp-includes/` directories.
- Site content (themes, plugins, uploads) is under `wp-content/`.

## Prerequisites

- PHP (version compatible with the WordPress version included)
- A web server (Apache, Nginx, or built-in PHP server)
- MySQL or compatible database

## Quick start (local)

1. Copy the repository to your web server document root or configure your web server to point to the repository directory.
2. Create a MySQL database and user for the site.
3. Copy `wp-config-sample.php` to `wp-config.php` and fill in DB credentials (or use the existing `wp-config.php` if already configured).
4. Ensure the `wp-content/uploads/` directory is writable by the web server.
5. Visit the site in your browser and follow the WordPress install process if needed.

Notes:
- `wp-config.php` may contain sensitive database credentials — avoid committing production credentials to version control.
- If this is a backup, you might need to import the database dump separately.

## Development notes

- Use a local development environment (e.g., LocalWP, Docker, WAMP/MAMP) to run this site safely.
- Keep plugins and themes updated. Test updates in a staging environment before production.

## License

This repository includes WordPress core files which are licensed under the GNU General Public License v2 or later. Any custom code or themes included may have their own licenses — check individual files.

## Contact

For questions, check repository owner or project documentation.
