# AI Clip Machine — Public Website

Public informational website for **AI Clip Machine**, a local-first Windows video clipping and creator publishing project associated with **StreamerClipz16**.

This is a standalone public website, **not** the private AI Clip Machine codebase. It contains no source footage, developer API secrets, OAuth tokens, or private account information.

## Website pages
- `index.html` — homepage
- `features.html` — capabilities and limitations
- `how-it-works.html` — creator workflow
- `faq.html` — FAQ
- `terms.html` — Terms of Service (draft)
- `privacy.html` — Privacy Policy (draft)
- `contact.html` — public support and privacy contact
- `styles.css` — responsive styling

## Publish using GitHub Pages

In the **public** GitHub repository, go to **Settings → Pages → Build and deployment**. Under **Source** choose *Deploy from a branch*, then choose **main** and **/(root)**; Save. Do not enable Pages in the private software repository.

Expected site URL (verify it after deployment):

https://irmode.github.io/AI-Clip-Machine-Site/

Expected TikTok app form URLs, **only after testing that they actually load**:
- Website: https://irmode.github.io/AI-Clip-Machine-Site/
- Terms: https://irmode.github.io/AI-Clip-Machine-Site/terms.html
- Privacy: https://irmode.github.io/AI-Clip-Machine-Site/privacy.html

TikTok may require URL-prefix ownership verification of these pages; DNS/domain verification for `github.io` generally isn't possible for an individual repository subpath. If TikTok requires a file token, add the exact token file at the location TikTok specifies.

## Before submission

- Terms and Privacy are operator-review drafts, not reviewed legal advice. Update them to match the actual deployment, product, and operator contact before public launch.
- This site does **not** turn an internal/personal-use uploader into an API-eligible public application. TikTok may decline its Content Posting API application.
- Hosting on GitHub Pages is free; **repository ownership is public** and shows the GitHub username.
- No credentials, real source footage, private clips or access tokens belong in this repository.
