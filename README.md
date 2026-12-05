# Craft & Code ZA website — how to put it live

This folder holds the files for craftncode.co.za:

- `index.html` is the whole website.
- `CNAME` tells GitHub Pages which domain the site uses. Don't rename or delete it.

## 1. Upload to GitHub (about 10 minutes)

1. Create a free account at github.com.
2. Click **New repository**. Name it `craftncode-site`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html`, `CNAME` and this README, then click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick **main** and **/(root)**, then click **Save**.
5. On the same page, under **Custom domain**, make sure it says `craftncode.co.za`.

## 2. Point your GoDaddy domain at GitHub

In GoDaddy, go to **My Products → craftncode.co.za → DNS**. Delete any existing "A" record named `@` (often called "Parked"), then add:

| Type  | Name | Value                     |
|-------|------|---------------------------|
| A     | @    | 185.199.108.153           |
| A     | @    | 185.199.109.153           |
| A     | @    | 185.199.110.153           |
| A     | @    | 185.199.111.153           |
| CNAME | www  | YOURGITHUBNAME.github.io  |

Replace `YOURGITHUBNAME` with your GitHub username. If a `www` CNAME record already exists, edit it instead of adding a new one.

The change can take anywhere from a few minutes to 24 hours. Once the site loads, go back to **Settings → Pages** on GitHub and tick **Enforce HTTPS** so the padlock shows.

## 3. Make the contact form send to your inbox (optional but recommended)

Right now, clicking "Book my free call" opens the visitor's own email app with a message to craftandcodeza@gmail.com already filled in. To get enquiries delivered straight to your inbox instead:

1. Sign up for free at formspree.io with craftandcodeza@gmail.com and create a new form.
2. Copy the form ID. It's the last part of the address it gives you, for example `https://formspree.io/f/xyzabcde` means the ID is `xyzabcde`.
3. In `index.html`, find `data-formspree-id=""` and put the ID between the quotes: `data-formspree-id="xyzabcde"`.
4. Upload the updated `index.html` to GitHub again. It replaces the old file.

## Making changes later

Edit `index.html` (or ask Claude to change it), then upload it to the repository again. The live site updates within a minute or two.
