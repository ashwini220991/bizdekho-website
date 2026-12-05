# BizDekho Enterprise: Coming Soon page

The first page of www.bizdekho.in. It is a single page with no build step: plain HTML, CSS and JavaScript.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole page (styles, script and logo are inside it) |
| `favicon.ico`, `favicon.svg`, `favicon-*.png` | Browser tab icons |
| `apple-touch-icon.png`, `android-chrome-*.png`, `maskable-icon-512x512.png`, `site.webmanifest` | Icons for phone home screens |
| `og-image-1200x630.png` | The picture shown when the link is shared on WhatsApp, Facebook, LinkedIn and so on |
| `assets/logo/` | Logo files (normal and dark-background versions) for later pages |
| `.gitignore` | Tells Git to skip Mac `.DS_Store` files |

The fonts (Shrikhand and Poppins) load from Google Fonts, so you need an internet connection to see them.

---

## Step 1: Unzip

1. Download `bizdekho-website.zip` to your MacBook (it usually lands in **Downloads**).
2. Double-click the zip. A folder called `bizdekho-website` appears.
3. Move that folder somewhere easy to find, for example your **Documents** folder.

## Step 2: Test it on your Mac

**Quick look:** double-click `index.html`. It opens in Safari or Chrome.

**Proper test (recommended, works like a real website):**

1. Open **Terminal** (press `Cmd + Space`, type `Terminal`, press Enter).
2. Go into the folder:
   ```bash
   cd ~/Documents/bizdekho-website
   ```
3. Start a small local web server (Python 3 is already on most Macs):
   ```bash
   python3 -m http.server 8000
   ```
   If the Mac asks to install "command line developer tools", click **Install**, wait, then run the command again.
4. Open **http://localhost:8000** in your browser.
5. When finished, go back to Terminal and press `Ctrl + C` to stop the server.

**Checklist while testing:**

- [ ] The BizDekho logo shows at the top left
- [ ] The googly eyes follow the mouse and blink
- [ ] "Coming Soon!" and "You Ask, We Deliver" show correctly
- [ ] Typing a wrong email in the box and pressing **Notify me** shows an error; a correct email shows a thank-you
- [ ] The footer links open: both emails, Instagram, YouTube
- [ ] The page looks good on a phone: in Chrome press `Cmd + Option + I`, then click the phone icon
- [ ] Dark mode: System Settings → Appearance → Dark, then reload the page

> Note: the **Notify me** box does not save emails yet. It only shows a message. Saving emails will be connected when the site is hosted.

## Step 3: Put it on GitHub

### 3a. One-time setup (skip if already done on this Mac)

1. Check Git is installed:
   ```bash
   git --version
   ```
   If it isn't, the Mac offers to install it. Click **Install**.
2. Tell Git your name and the email of your GitHub account:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your-github-email@example.com"
   ```

### 3b. Create an empty repository on GitHub

1. Sign in at https://github.com.
2. Click **+** (top right) → **New repository**.
3. Repository name: `bizdekho-website`.
4. Choose **Private** (or Public if you plan to host it free on GitHub Pages).
5. **Do not** tick "Add a README", ".gitignore" or "license". This folder already has them.
6. Click **Create repository**. Keep that page open; you need its URL, which looks like
   `https://github.com/YOUR-USERNAME/bizdekho-website.git`.

### 3c. Push the code

In Terminal:

```bash
cd ~/Documents/bizdekho-website
git init
git add .
git commit -m "Add BizDekho coming soon page"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/bizdekho-website.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

**When it asks for a password:** GitHub doesn't accept your normal password here. Use a token instead:

1. On GitHub: profile picture → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
2. Give it a name, tick **repo**, and click **Generate token**.
3. Copy the token and paste it when Terminal asks for the password. Nothing shows while you paste; that's normal. Press Enter.

(Easier alternative: install **GitHub Desktop** from https://desktop.github.com, sign in, then choose **File → Add Local Repository** and pick this folder.)

Reload the GitHub page. You should see all the files.

### 3d. Making changes later

```bash
cd ~/Documents/bizdekho-website
# edit files, test again with: python3 -m http.server 8000
git add .
git commit -m "Describe what you changed"
git push
```

---

## Not done yet

- **Going live on www.bizdekho.in.** The page isn't on the domain yet. We'll choose hosting next (for example GitHub Pages, Netlify or Vercel, all free for a page like this) and point the GoDaddy domain to it.
- **Saving "Notify me" emails.** This is connected together with hosting.
