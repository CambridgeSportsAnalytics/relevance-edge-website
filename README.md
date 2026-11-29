# The Relevance Edge website

This is the home page for our book, *The Relevance Edge: A New Science of Sports Prediction*, coming from Wiley in April 2027. It lives at <https://relevance-edge.csanalytics.io/>, and it's also where the QR code in print materials will send people.

We kept it simple on purpose: one HTML page and one stylesheet. There's no framework and nothing to build, so anyone on the team can open `index.html`, change a sentence and push.

## What's in here

- `index.html` is the whole page, including the title, description and share preview tags at the top.
- `styles.css` has all the styling. The colors are defined at the top, pulled from the book cover.
- `assets/book-cover.jpg` is the cover Wiley gave us. Please don't edit or crop it.
- `assets/social-card.png` is the image people see when the link is shared on LinkedIn, Slack, iMessage and so on.
- `tools/social-card.html` is the page we screenshot to make that social card.
- `CNAME` and `.nojekyll` are small files GitHub Pages needs. You can leave them alone.

## Looking at it on your machine

You don't need to commit anything to see your changes. From this folder, run:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000/>, then save and refresh as you go. Press Ctrl+C in the terminal when you're done.

If you want to check it on your phone, run `python3 -m http.server 8000 --bind 0.0.0.0` instead. Then open `http://<your-laptop-ip>:8000/` on a phone that's on the same Wi-Fi. On a Mac, `ipconfig getifaddr en0` gives you the IP.

## Keeping the details right

The book details on the page come from the [Wiley listing](https://www.wiley.com/en-us/shop/general-introductory-business-management/the-relevance-edge-a-new-science-of-sports-prediction-p-9781394484195) and the [Amazon listing](https://www.amazon.com/dp/1394484194): the format, page count, publication date, ISBN and table of contents. If either listing changes, please update the page to match.

The descriptive copy is Wiley's own wording, taken word for word from their product description. That covers the line under the subtitle, the premise paragraphs, the "What readers will learn" list, the contents and "Who it's for" paragraphs, and the introduction in the authors section. Please keep it in step with Wiley rather than rewording it. If Wiley updates their description, copy the new text across. The headings and short labels are ours, so feel free to adjust those.

When the book actually ships, a few things need to change in `index.html`:

- the "Preorder" button in the header, and the "Preorder from Wiley" and "Preorder on Amazon" buttons, which appear twice
- the "Available April 2027" heading near the bottom
- the "Hardcover · Wiley · April 2027" line under the hero buttons, if the date moves

We only put things on the page that we can stand behind. Bios, author photos, endorsements and excerpts are welcome additions once they're approved, but please don't add placeholders in the meantime.

## Swapping in a new cover

If Wiley sends a higher-resolution cover, replace `assets/book-cover.jpg` with it. If the size is different from 691 × 1024, update the `width` and `height` on the cover image in `index.html` and in `tools/social-card.html` so the page doesn't jump while loading.

After that, remake the social card so the link previews match:

1. Start the local server as above.
2. Open <http://localhost:8000/tools/social-card.html> in Chrome.
3. In DevTools device mode, set the size to 1200 × 630 and use "Capture screenshot".
4. Save the result over `assets/social-card.png`.

## Putting it live

The site is hosted with GitHub Pages from the `CambridgeSportsAnalytics/relevance-edge-website` repo. The first time around:

1. Push to `main`.
2. In the repo, go to **Settings > Pages**, pick **Deploy from a branch**, then choose `main` and `/ (root)`.
3. Check that the default GitHub Pages address loads correctly before touching the domain.
4. In the same settings page, set the custom domain to `relevance-edge.csanalytics.io`. The `CNAME` file in this repo already has it.
5. Wherever we manage DNS for `csanalytics.io`, add a CNAME record named `relevance-edge` that points to `cambridgesportsanalytics.github.io`. Don't change any of the other records.
6. Give GitHub a little while to issue the certificate, then turn on **Enforce HTTPS**.
7. Open the live site, click through every link, and paste the URL into Slack or LinkedIn to make sure the preview shows the social card.

GitHub's own guide is here if anything looks different: [Configuring a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

After that first setup, any push to `main` updates the live site within a minute or two.

## The short link for the QR code

For print, we'd like the QR code to point at something short like `book.csanalytics.io` that forwards to the main site. That way we can change where it goes later without reprinting anything.

That forwarding has to be a real redirect (a 302 to `https://relevance-edge.csanalytics.io/`) set up in Cloudflare or our AWS setup. A DNS record on its own can't do it. Please don't add it as a second custom domain on this GitHub Pages site either. A few things to get right:

- Keep any `?` tracking parameters on the link if we want to know where scans came from.
- Mark the redirect as not cacheable, so changing it later takes effect right away.
- Try it with both `http://` and `https://`.

Only make the QR code once the short link works. Print a test copy and scan it with a few different phones before it goes anywhere official.

## Analytics

There aren't any yet. If we decide to add some, let's keep it privacy-friendly and limited to visits and clicks on the retailer links. A click on "Preorder" isn't a sale, so let's not report it as one.
