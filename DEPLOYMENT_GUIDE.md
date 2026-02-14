# Sprint Activity Tracker - Deployment Guide

## 📦 Files Required for Hosting

This is a **self-contained single-page application**. You only need ONE file to host it:

### Required File:
- **sprint-tracker.html** (95KB)

That's it! No additional CSS, JavaScript, or dependency files needed.

---

## 🌐 External Dependencies (CDN)

The application uses these CDN libraries (automatically loaded from the internet):

1. **Chart.js** - For visual analytics charts
   - CDN: `https://cdn.jsdelivr.net/npm/chart.js`
   
2. **SheetJS (xlsx.js)** - For Excel import/export
   - CDN: `https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js`

**Note:** These are loaded automatically. No manual setup required. Internet connection required for these features to work.

---

## 🚀 Deployment Options

### Option 1: Simple File Server (Easiest)

**Any web server that can serve HTML files:**

1. Upload `sprint-tracker.html` to your server
2. Access via: `https://yourdomain.com/sprint-tracker.html`

**Examples:**
- Apache: Copy to `/var/www/html/`
- Nginx: Copy to `/usr/share/nginx/html/`
- IIS: Copy to `C:\inetpub\wwwroot\`

### Option 2: GitHub Pages (Free Hosting)

1. Create a GitHub repository
2. Upload `sprint-tracker.html`
3. Rename to `index.html` (for default page)
4. Enable GitHub Pages in Settings
5. Access via: `https://yourusername.github.io/repo-name/`

**Steps:**
```bash
git init
git add sprint-tracker.html
git commit -m "Add Sprint Tracker"
git branch -M main
git remote add origin https://github.com/yourusername/sprint-tracker.git
git push -u origin main
```

Then: GitHub → Settings → Pages → Source: main branch → Save

### Option 3: Netlify (Free, With Drag & Drop)

1. Go to https://www.netlify.com
2. Sign up (free account)
3. Drag and drop `sprint-tracker.html`
4. Get instant URL: `https://random-name.netlify.app`
5. Optional: Configure custom domain

### Option 4: Vercel (Free, Instant Deploy)

1. Go to https://vercel.com
2. Sign up (free account)
3. Create new project
4. Upload `sprint-tracker.html`
5. Deploy instantly
6. Access via: `https://your-project.vercel.app`

### Option 5: Firebase Hosting (Free)

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# Copy sprint-tracker.html to public folder
firebase deploy
```

### Option 6: AWS S3 Static Website (Pay-as-you-go)

1. Create S3 bucket
2. Enable static website hosting
3. Upload `sprint-tracker.html`
4. Make bucket public
5. Access via S3 website URL

### Option 7: Azure Static Web Apps (Free tier available)

1. Create Azure account
2. Create Static Web App
3. Upload `sprint-tracker.html`
4. Deploy

### Option 8: Local Testing (Before Deployment)

**Option A: Python Simple Server**
```bash
cd /path/to/file
python -m http.server 8000
# Open: http://localhost:8000/sprint-tracker.html
```

**Option B: Node.js http-server**
```bash
npm install -g http-server
cd /path/to/file
http-server
# Open: http://localhost:8080/sprint-tracker.html
```

**Option C: PHP Built-in Server**
```bash
cd /path/to/file
php -S localhost:8000
# Open: http://localhost:8000/sprint-tracker.html
```

**Option D: VS Code Live Server Extension**
- Install "Live Server" extension
- Right-click on file → "Open with Live Server"

---

## 📋 Server Requirements

### Minimum Requirements:
- ✅ Can serve HTML files
- ✅ Internet connection (for CDN libraries)
- ✅ Modern web browser support

### No Special Requirements:
- ❌ No PHP needed
- ❌ No Node.js needed
- ❌ No database needed
- ❌ No server-side processing needed
- ❌ No build process needed

### Browser Compatibility:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

---

## 💾 Data Storage

**Important:** All data is stored in browser's localStorage:

- ✅ No database required
- ✅ Data persists between sessions
- ✅ Works offline (after first load)
- ⚠️ Data is browser-specific
- ⚠️ Clearing browser data will erase all entries
- ⚠️ Not shared between different browsers/devices

### Backup Strategy:
1. Use "Export to Excel" feature regularly
2. Save exported Excel files as backups
3. Use "Import Excel" to restore data

---

## 🔒 Security Considerations

### This Application:
- ✅ No backend vulnerabilities (no server-side code)
- ✅ No database injection risks
- ✅ All data stored client-side
- ✅ No user authentication needed

### Recommendations:
1. **HTTPS:** Use HTTPS in production (prevents data interception)
2. **Access Control:** Use server-level authentication if needed
3. **Backups:** Regular Excel exports for data safety
4. **Updates:** Keep a version number in filename for tracking

---

## 📁 File Structure for Deployment

### Single File Deployment:
```
your-server/
└── sprint-tracker.html
```

### With Custom Domain:
```
your-domain.com/
└── sprint-tracker.html

Access via: https://your-domain.com/sprint-tracker.html
```

### As Default Page:
```
your-domain.com/
└── index.html (renamed from sprint-tracker.html)

Access via: https://your-domain.com/
```

---

## 🌍 CDN Fallback (Optional)

If you want to work offline or have backup CDN, you can download the libraries:

### Download CDN Files:
1. **Chart.js**: https://cdn.jsdelivr.net/npm/chart.js
2. **XLSX.js**: https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js

### File Structure with Local Libraries:
```
your-server/
├── sprint-tracker.html
├── js/
│   ├── chart.min.js
│   └── xlsx.full.min.js
```

### Update HTML Script Tags:
Replace CDN URLs with local paths:
```html
<!-- OLD (CDN) -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<!-- NEW (Local) -->
<script src="js/chart.min.js"></script>
```

---

## 🧪 Testing Before Production

### Checklist:
- [ ] Upload file to test server
- [ ] Open in browser
- [ ] Create test sprint
- [ ] Add test build
- [ ] Add sprint activity
- [ ] Check dashboard updates
- [ ] Export to Excel (test download)
- [ ] Import from Excel (test upload)
- [ ] Test on mobile device
- [ ] Check console for errors (F12)

---

## 🔧 Troubleshooting

### Issue: Page shows but no functionality
**Cause:** CDN libraries blocked or not loading
**Fix:** 
- Check internet connection
- Check browser console for errors
- Try downloading libraries locally

### Issue: Data disappears after browser close
**Cause:** Browser in incognito/private mode
**Fix:** Use normal browsing mode

### Issue: Excel export not working
**Cause:** XLSX library not loaded
**Fix:** Check console, verify CDN access

### Issue: Charts not showing
**Cause:** Chart.js not loaded
**Fix:** Check console, verify CDN access

---

## 📊 Performance Tips

1. **File Size:** 95KB - loads instantly
2. **Caching:** Enable browser caching
3. **Compression:** Enable gzip on server
4. **CDN:** Libraries cached by browser

### Apache .htaccess (Optional):
```apache
# Enable gzip compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html
</IfModule>

# Enable caching
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType text/html "access plus 1 day"
</IfModule>
```

### Nginx Configuration (Optional):
```nginx
location /sprint-tracker.html {
    gzip on;
    gzip_types text/html;
    expires 1d;
}
```

---

## 🎯 Quick Start Commands

### Apache:
```bash
sudo cp sprint-tracker.html /var/www/html/
sudo systemctl restart apache2
```

### Nginx:
```bash
sudo cp sprint-tracker.html /usr/share/nginx/html/
sudo systemctl restart nginx
```

### Python Test Server:
```bash
python -m http.server 8000
```

### Access:
```
http://localhost:8000/sprint-tracker.html
http://your-server-ip/sprint-tracker.html
https://your-domain.com/sprint-tracker.html
```

---

## 📝 Version Management

### Recommended Naming:
- `sprint-tracker-v1.0.html`
- `sprint-tracker-v1.1.html`
- `sprint-tracker-2024-02-14.html`

### Keep Multiple Versions:
```
your-server/
├── sprint-tracker.html (latest)
├── sprint-tracker-v1.0.html (backup)
└── sprint-tracker-v1.1.html (backup)
```

---

## ✅ Deployment Checklist

- [ ] File uploaded to server
- [ ] File accessible via URL
- [ ] Internet connection available (for CDN)
- [ ] Tested in target browsers
- [ ] HTTPS enabled (production)
- [ ] Backup strategy in place
- [ ] Users informed about data storage (localStorage)
- [ ] Excel export/import tested
- [ ] Mobile responsiveness checked
- [ ] Documentation shared with users

---

## 🎉 You're Ready to Deploy!

Just upload `sprint-tracker.html` to any web server and you're done!

**No build process. No dependencies. No complications.**

---

## 📞 Support

For issues or questions, refer to:
- `ALL_CHANGES_APPLIED.md` - Feature documentation
- `RELEASES_COUNT_FIX.md` - Releases troubleshooting
- Browser console (F12) - Debug information
