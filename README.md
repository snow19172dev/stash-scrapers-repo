Source index URL: [`https://snow19172dev.github.io/stash-scrapers-repo/main/index.yml`](https://snow19172dev.github.io/stash-scrapers-repo/main/index.yml)

## Installation

The easiest way is to add the plugin source to Stash:

1. In Stash, go to **Settings → Metadata Providers**.
2. Under **Available Scrapers**, click **Add Source**.
3. Enter a name (for example `snow19172dev-stash-scrapers-repo`) and the source URL:

   ```
   https://snow19172.github.io/snow19172-stash-plugins/main/index.yml
   ```

4. Confirm, then tick **the requested scraper** in the list of available scrapers and click **Install**.
5. Hard-reload the page (Ctrl+F5) to ensure the JavaScript is loaded.

Updates are offered in the **Installed Scrapers** section of the same page.

## Manual Installation

1. Put the folder `the requested scraper name` into the scrapers directory of Stash (next to `config.yml`, typically `~/.stash/scrapers/`).
2. In Stash, click **Reload scrapers** under *Settings → Metadata Providers*.
3. Hard-reload the page (Ctrl+F5) to ensure that the JavaScript is loaded.
4. 
## License

The default license is set to [AGPL-3.0](/LICENCE).
