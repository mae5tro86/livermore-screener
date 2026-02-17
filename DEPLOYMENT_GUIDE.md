# Deploy Your Livermore Stock Screener as a Web App

## 🎯 What You'll Get

After deployment:
- ✅ Public URL anyone can access
- ✅ Works on all devices (phone, tablet, desktop)
- ✅ Installable as an app (Add to Home Screen)
- ✅ Works offline after first visit
- ✅ No backend needed
- ✅ Free hosting options

---

## 🚀 Option 1: GitHub Pages (Easiest - 5 Minutes)

### Step 1: Create GitHub Account
Go to https://github.com/signup (if you don't have one)

### Step 2: Create New Repository
1. Click **"+"** → **"New repository"**
2. Name: `livermore-screener`
3. Description: "Stock screening web app"
4. **Public** repository
5. Click **"Create repository"**

### Step 3: Upload Files
1. Click **"uploading an existing file"**
2. Drag ALL these files:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Click **"Commit changes"**

### Step 4: Enable GitHub Pages
1. Go to **Settings** → **Pages**
2. Source: **"Deploy from a branch"**
3. Branch: **main** / **root**
4. Click **Save**
5. Wait 1-2 minutes

### Step 5: Get Your URL
Your app is now live at:
```
https://YOUR-USERNAME.github.io/livermore-screener/
```

**That's it!** Share this URL with anyone! 🎉

---

## 🚀 Option 2: Netlify (Drag & Drop - 30 Seconds)

### Step 1: Go to Netlify
Visit: https://app.netlify.com/drop

### Step 2: Drag Folder
Drag your `webapp` folder onto the page

### Step 3: Get URL
Instant deployment! URL appears immediately:
```
https://random-name-123.netlify.app
```

### Optional: Custom Domain
- Click **"Domain settings"**
- Add your own domain (free)

---

## 🚀 Option 3: Vercel (CLI - For Developers)

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Deploy
```bash
cd webapp
vercel
```

### Step 3: Answer Prompts
- Setup and deploy: **Y**
- Scope: Choose your account
- Link to existing project: **N**
- Project name: `livermore-screener`
- Directory: `./`
- Override settings: **N**

**Done!** URL appears: `https://livermore-screener.vercel.app`

---

## 🚀 Option 4: Cloudflare Pages (Fast & Free)

### Step 1: Create Cloudflare Account
Visit: https://pages.cloudflare.com

### Step 2: Create New Project
1. Click **"Create a project"**
2. **"Upload assets"**
3. Drag all files
4. Project name: `livermore-screener`
5. Click **"Deploy"**

### Step 3: Get URL
```
https://livermore-screener.pages.dev
```

Ultra-fast with global CDN!

---

## 🚀 Option 5: Firebase Hosting (Google)

### Step 1: Install Firebase CLI
```bash
npm install -g firebase-tools
```

### Step 2: Login and Init
```bash
firebase login
cd webapp
firebase init hosting
```

### Step 3: Configure
- Use existing project or create new
- Public directory: `.`
- Single-page app: **No**
- GitHub integration: Optional

### Step 4: Deploy
```bash
firebase deploy
```

URL: `https://your-project.web.app`

---

## 📱 Making It Installable (PWA)

Your app is already configured as a PWA! Here's what users see:

### On Android (Chrome):
1. Visit your URL
2. Banner appears: **"📱 Install App"**
3. Tap **"Install"**
4. App icon appears on home screen
5. Opens like a native app!

### On iPhone (Safari):
1. Visit your URL
2. Tap **Share** button (□↑)
3. **"Add to Home Screen"**
4. Tap **"Add"**
5. App on home screen!

### On Desktop (Chrome/Edge):
1. Visit your URL
2. Click **⊕** icon in address bar
3. **"Install"**
4. App in dock/taskbar!

---

## 🎨 Customization

### Change App Name
Edit `manifest.json`:
```json
{
  "name": "My Stock Screener",
  "short_name": "Stocks"
}
```

### Change Colors
Edit `index.html` CSS:
```css
background: #your-color;
```

And `manifest.json`:
```json
{
  "theme_color": "#your-color",
  "background_color": "#your-color"
}
```

### Add Custom Domain

**GitHub Pages:**
1. Buy domain (Namecheap, GoDaddy, etc.)
2. Settings → Pages → Custom domain
3. Add your domain
4. Update DNS: `CNAME` to `username.github.io`

**Netlify/Vercel:**
- Dashboard → Domain settings
- Add custom domain
- Follow DNS instructions

---

## 🔧 Local Testing Before Deploy

### Option 1: Python
```bash
cd webapp
python3 -m http.server 8000
```
Visit: `http://localhost:8000`

### Option 2: Node.js
```bash
npm install -g http-server
cd webapp
http-server -p 8000
```

### Option 3: PHP
```bash
cd webapp
php -S localhost:8000
```

---

## 📊 Tracking Usage (Optional)

### Google Analytics (Free)

1. Get tracking ID from https://analytics.google.com
2. Add to `index.html` before `</head>`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Simple Analytics (Privacy-friendly)

```html
<script async defer src="https://scripts.simpleanalyticscdn.com/latest.js"></script>
```

---

## 🔐 Security Best Practices

### 1. Hide API Key

**Problem:** API key visible in HTML  
**Solution:** Let users enter their own key (already implemented!)

Or create a backend proxy (see previous guides).

### 2. HTTPS Only

All hosting options provide free HTTPS automatically.

### 3. Rate Limiting

Twelve Data handles this. Users should get their own API keys.

---

## 🚀 Advanced: Custom Backend (Optional)

Want to hide API keys completely? Add a backend:

### Quick Backend with Netlify Functions

1. Create `netlify/functions/stock.js`:
```javascript
const fetch = require('node-fetch');

exports.handler = async (event) => {
  const symbol = event.queryStringParameters.symbol;
  const apiKey = process.env.TWELVE_DATA_KEY; // Hide key!
  
  const response = await fetch(
    `https://api.twelvedata.com/quote?symbol=${symbol}&apikey=${apiKey}`
  );
  
  const data = await response.json();
  
  return {
    statusCode: 200,
    body: JSON.stringify(data)
  };
};
```

2. Add environment variable in Netlify dashboard
3. Update app to call `/api/stock?symbol=AAPL`

---

## 📈 Monitoring & Updates

### Check Uptime
- **UptimeRobot** (free): https://uptimerobot.com
- Pings your URL every 5 minutes
- Email alerts if down

### Update App
Just upload new files! No app store approval needed.

**GitHub Pages:**
- Push new files to GitHub
- Auto-deploys in 1-2 minutes

**Netlify:**
- Drag new files again
- Instant update

**Vercel:**
- Run `vercel --prod`
- Deploys in seconds

---

## 💡 Pro Tips

### 1. Add to Multiple Platforms
Deploy to both GitHub Pages AND Netlify. Use one as backup.

### 2. Use GitHub Actions
Auto-deploy on every commit:

`.github/workflows/deploy.yml`:
```yaml
name: Deploy
on: [push]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

### 3. Custom Splash Screen
Add to `manifest.json`:
```json
{
  "splash_pages": null,
  "background_color": "#0f0f1e"
}
```

### 4. Share Button
Add social sharing:
```javascript
if (navigator.share) {
  navigator.share({
    title: 'Livermore Stock Screener',
    url: window.location.href
  });
}
```

---

## 🎯 Recommended Setup

**For Most Users:**
1. ✅ Deploy to **GitHub Pages** (free, reliable)
2. ✅ Add to **Netlify** (backup, faster)
3. ✅ Custom domain (optional, professional)
4. ✅ Google Analytics (track usage)

**For Serious Users:**
1. ✅ Vercel or Cloudflare Pages (fastest)
2. ✅ Backend API (hide keys)
3. ✅ Custom domain
4. ✅ Monitoring (UptimeRobot)

---

## 📦 What's Included

Your webapp folder has everything needed:
```
webapp/
├── index.html          # Main app (working version!)
├── manifest.json       # PWA configuration
├── sw.js              # Service worker (offline support)
├── icon-192.png       # App icon (small)
└── icon-512.png       # App icon (large)
```

**Total size:** ~100 KB  
**Load time:** < 1 second  
**Works offline:** Yes (after first visit)

---

## 🎓 Testing Your Deployment

### Checklist:
- [ ] URL loads the app
- [ ] Can scan stocks
- [ ] Real data appears (green LIVE badges)
- [ ] Install banner appears (wait 30 sec)
- [ ] Can install to home screen
- [ ] Works offline (close internet, reload)
- [ ] Responsive on phone, tablet, desktop

### PWA Testing Tool
Visit: https://www.pwabuilder.com/

Enter your URL → Get PWA score

---

## 🐛 Troubleshooting

### "Site not loading"
- Wait 2-3 minutes after deployment
- Check branch is set to `main`
- Check files are in root directory

### "Install button not showing"
- Must be HTTPS (all options provide this)
- Must visit site twice (browser requirement)
- Wait 30 seconds
- Check browser console for errors

### "Icons not showing"
- Verify `icon-192.png` and `icon-512.png` uploaded
- Check paths in `manifest.json`
- Clear browser cache

---

## 🎉 Success!

Once deployed, you have:
- ✅ Professional web app
- ✅ Works on all devices
- ✅ Installable like native app
- ✅ Shareable URL
- ✅ No maintenance needed
- ✅ Free hosting
- ✅ Real-time stock data

**Share your URL and let others use your screener!** 🚀📈

---

## 📞 Next Steps

1. **Deploy** using one of the methods above
2. **Test** on your phone
3. **Install** to home screen
4. **Share** URL with friends
5. **Enjoy** your professional stock screener!

**Your stock screening app is now live!** 🎊
