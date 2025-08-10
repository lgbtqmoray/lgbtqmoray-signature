# LGBTQ Moray — Email Signature

This repo contains the PNG banner for your email signature and ready-to-use HTML.

## Files
- `email-signature.png` — the banner image
- `signature.html` — copy/paste HTML for your email client
- `index.html` — a simple preview page (also useful to confirm hosting works)

## Publish on GitHub Pages
1. Create a new public repository on GitHub (e.g., `lgbtqmoray-signature`).
2. Upload these files to the **root** of the repo.
3. Go to **Settings → Pages** and set:
   - **Source:** `main` branch
   - **Folder:** `/ (root)`
4. Wait ~1 minute. Your site will be live at:
   `https://YOUR_GITHUB_USERNAME.github.io/lgbtqmoray-signature/`

## Direct image URL
Once Pages is live, your direct image URL will be:
```
https://YOUR_GITHUB_USERNAME.github.io/lgbtqmoray-signature/email-signature.png
```
Replace `YOUR_GITHUB_USERNAME` with your GitHub username.

## Apple Mail HTML
Use this in your signature (replace the URL with your own):

```html
<table cellpadding="0" cellspacing="0" border="0" style="font-family: Arial, sans-serif; font-size: 14px; line-height: 1.4;">
  <tr>
    <td>
      <img src="https://YOUR_GITHUB_USERNAME.github.io/lgbtqmoray-signature/email-signature.png" alt="LGBTQ Moray Email Signature" style="max-width:600px; height:auto; display:block;">
    </td>
  </tr>
</table>
```
