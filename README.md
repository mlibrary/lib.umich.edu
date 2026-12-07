# lib.umich.edu

[lib.umich.edu](https://lib.umich.edu/) is the University of Michigan Library website. It is built with [Astro](https://astro.build/) and uses [Drupal](https://www.drupal.org/) as its content management system.

## 🚀 Quick start

1. **Clone the repository.**

   ```shell
   gh repo clone mlibrary/lib.umich.edu
   cd lib.umich.edu
   ```

2. **Install dependencies.**

   Use Node.js LTS and npm, then install the locked dependencies:

   ```shell
   npm ci
   ```

3. **Configure the Drupal CMS (optional).**

   The site fetches content from the production CMS by default:

   ```text
   DRUPAL_URL=https://cms.lib.umich.edu/
   ```

   To use the staging CMS, set `DRUPAL_URL` to `https://cms.staging.lib.umich.edu/`. On macOS or Linux, you can use the provided script:

   ```shell
   npm run dev:staging
   ```

   In PowerShell, set the variable before starting the development server:

   ```powershell
   $env:DRUPAL_URL = "https://cms.staging.lib.umich.edu/"
   npm run dev
   ```

   `DRUPAL_REQUEST_TIMEOUT` optionally sets the timeout for individual Drupal requests in milliseconds; the default is `60000`.

4. **Start developing.**

   ```shell
   npm run dev
   ```

   Astro serves the site at `http://localhost:4321/`. The `npm start` script is an alias for `npm run dev`.

## 🛠️ Build and checks

Create a production build in `dist/`:

```shell
npm run build
```

By default, the build uses the production CMS. To allow crawlers in the generated `robots.txt` for a production deployment, set `ROBOTSTXT_MODE=production`. If it is unset or set to another value, the generated file blocks crawlers.

Preview a completed build locally:

```shell
npm run preview
```

Run the Astro type and content checks, or lint the JavaScript files:

```shell
npm run check
npm run lint
```

## ❔ Help and troubleshooting

If you change branches and encounter stale content, restart the development server. To regenerate Astro's generated types, run:

```shell
npx astro sync
```
