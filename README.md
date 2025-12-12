# Geetha Wealth LLP - Website

A professional single-page website for Geetha Wealth LLP - Mutual Fund Distribution and Insurance services.

## Features

- 🎨 **Modern, Premium Design** - Navy & gold color scheme with refined typography
- 📱 **Fully Responsive** - Works on desktop, tablet, and mobile
- 🧮 **4 Financial Calculators**:
  - SIP Calculator
  - Lumpsum Calculator
  - SWP (Systematic Withdrawal Plan) Calculator
  - Goal Planning Calculator
- ⭐ **Client Reviews Section**
- 📋 **Services Showcase** - MF, Insurance, Goal Planning, Tax Planning
- 📞 **Contact Section** with WhatsApp integration
- ⚖️ **AMFI/IRDAI Compliant Disclaimer**

---

## 🚀 How to Run Locally on Mac

### Option 1: Simple Double-Click (Easiest)

1. Download the `index.html` file
2. Double-click to open it in your default browser
3. That's it! The website will work fully offline.

### Option 2: Using Python (Built into Mac)

Open Terminal and run:

```bash
# Navigate to the folder containing index.html
cd /path/to/geetha-wealth

# Start a local server (Python 3 - default on newer Macs)
python3 -m http.server 8000

# Or if you have Python 2
python -m SimpleHTTPServer 8000
```

Then open your browser and go to: **http://localhost:8000**

### Option 3: Using Node.js (If you have it installed)

```bash
# Install a simple server globally (one-time)
npm install -g serve

# Navigate to your project folder
cd /path/to/geetha-wealth

# Start the server
serve .
```

Then open: **http://localhost:3000**

### Option 4: Using VS Code Live Server

1. Install [VS Code](https://code.visualstudio.com/)
2. Install the "Live Server" extension
3. Open the project folder in VS Code
4. Right-click on `index.html` → "Open with Live Server"

---

## 📁 Project Structure

```
geetha-wealth/
├── index.html      # Complete website (single file)
└── README.md       # This file
```

The entire website is contained in a single HTML file with embedded CSS and JavaScript - no build tools or dependencies required!

---

## ✏️ Customization Guide

### Update Contact Information

Search for these sections in `index.html`:

```html
<!-- Phone Number -->
<a href="tel:+919876543210" ...>
    <p>+91 98765 43210</p>
</a>

<!-- Email -->
<a href="mailto:hello@geethawealth.com" ...>
    <p>hello@geethawealth.com</p>
</a>

<!-- WhatsApp -->
<a href="https://wa.me/919876543210" ...>
```

### Update Stats (Hero Section)

```html
<div class="stat">
    <div class="stat-value">₹50<span>Cr+</span></div>
    <div class="stat-label">Assets Under Advice</div>
</div>
```

### Update ARN/License Numbers (Footer)

```html
<p>ARN: XXXXXX | IRDAI License: XXXXXX</p>
```

### Change Colors

Edit the CSS variables at the top of the `<style>` section:

```css
:root {
    --gold: #C9A962;        /* Primary accent */
    --navy: #1A2B4A;        /* Primary dark */
    --cream: #FDFBF7;       /* Background */
}
```

---

## 🌐 Deploying to the Internet

### Free Hosting Options:

1. **Netlify** (Recommended)
   - Go to [netlify.com](https://netlify.com)
   - Drag & drop your folder
   - Get a free URL instantly!

2. **GitHub Pages**
   - Create a GitHub repository
   - Upload `index.html`
   - Enable GitHub Pages in settings

3. **Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Import from GitHub or drag & drop

4. **Cloudflare Pages**
   - Free, fast CDN included
   - Connect to GitHub for auto-deploy

---

## 📝 Adding a Custom Domain

After hosting on Netlify/Vercel:

1. Buy a domain (GoDaddy, Namecheap, Google Domains)
2. In your hosting dashboard, add the custom domain
3. Update DNS settings as instructed
4. SSL certificate is usually auto-configured (free)

**Suggested domains:**
- geethawealth.com
- geethawealth.in
- geethawealthllp.com

---

## 📞 Support

For any customization help or issues, feel free to reach out!

---

*Built with ❤️ for Geetha Wealth LLP*
