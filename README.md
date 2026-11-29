# The Relevance Edge website

Static landing page for *The Relevance Edge: A New Science of Sports Prediction* (Wiley, 2027) by Megan Czasonis, Mark Kritzman, Cel Kulasekaran and David Turkington.

Canonical URL: <https://relevance-edge.csanalytics.io/>

Plain HTML and CSS. No framework, JavaScript runtime or build step.

```text
index.html               Page markup, metadata and JSON-LD
styles.css               All styles and design tokens
assets/book-cover.jpg    Wiley cover (691 x 1024), shown unaltered
assets/social-card.png   1200 x 630 Open Graph / Twitter image
assets/favicon.svg       Favicon
tools/social-card.html   Template used to render social-card.png
CNAME                    Custom domain for GitHub Pages
.nojekyll                Serve files as-is on GitHub Pages
```

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Content sources

Book details, synopsis themes, the table of contents, the audience list and author roles come from the Wiley product page and the Amazon listing as of November 2026. Re-check them before launch and whenever the book moves from preorder to purchase:

- Wiley: <https://www.wiley.com/en-us/shop/general-introductory-business-management/the-relevance-edge-a-new-science-of-sports-prediction-p-9781394484195>
- Amazon: <https://www.amazon.com/dp/1394484194>

When the book ships, change the "Preorder" button labels in `index.html` (header, hero and order section) and the "Available April 2027" heading.

## Replacing assets

**Cover.** Replace `assets/book-cover.jpg` with a publisher-approved high-resolution file. If the dimensions change, update the `width` and `height` attributes on the hero `<img>` and in `tools/social-card.html`. Keep the aspect ratio and do not edit the artwork.

**Social card.** Regenerate `assets/social-card.png` whenever the cover or title text changes. Serve the site locally, open `http://localhost:8000/tools/social-card.html` in a 1200 x 630 viewport and screenshot it, for example with Chrome DevTools device mode or Playwright:

```js
await page.setViewportSize({ width: 1200, height: 630 });
await page.goto('http://localhost:8000/tools/social-card.html');
await page.screenshot({ path: 'assets/social-card.png' });
```

## Deploying to GitHub Pages

1. Push to the repository's `main` branch.
2. In **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.
3. Confirm the default `https://<owner>.github.io/<repo>/` URL renders. All asset paths are relative, so the repository subpath works.
4. Under **Custom domain**, enter `relevance-edge.csanalytics.io` (the `CNAME` file already contains it). Verify the domain for the GitHub account or organization if prompted.
5. At the DNS provider for `csanalytics.io`, add a `CNAME` record for `relevance-edge` pointing to `cambridgesportsanalytics.github.io` (the owner of `CambridgeSportsAnalytics/relevance-edge-website`; no protocol, no repository path). Leave unrelated records untouched.
6. Once GitHub has provisioned the certificate, enable **Enforce HTTPS**.
7. Check the canonical URL, `https://relevance-edge.csanalytics.io/assets/social-card.png`, and every outbound link.

Reference: [Configuring a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Optional short URL for the QR code

`book.csanalytics.io` should be a separate HTTP 302 redirect to `https://relevance-edge.csanalytics.io/`, served by an HTTPS-capable redirect service such as Cloudflare Redirect Rules or existing AWS infrastructure (for example CloudFront with a CloudFront Function, or an S3 website redirect behind CloudFront). DNS alone cannot redirect, and adding a second custom domain to this Pages site is not a substitute.

- Preserve query strings if campaign attribution is wanted.
- Send `Cache-Control: no-store` where supported, so the target can change later.
- Test both `http://` and `https://` and confirm there is no redirect loop.

Generate the print QR code only after the short URL resolves correctly over HTTPS. Use strong dark-on-light contrast, a four-module quiet zone and vector export, and test a printed proof with several phones.

## Analytics

None is included. If approved later, prefer privacy-conscious measurement of landing visits and outbound retailer clicks, and do not report clicks as sales.
