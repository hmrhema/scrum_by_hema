# Sprint Activity Tracker - Deployment Package

## 📦 Package Contents

This package contains everything you need to host the Sprint Activity Tracker:

### Files Included:

1. **sprint-tracker.html** (95KB) - Main application file
2. **index.html** (3KB) - Optional landing page
3. **DEPLOYMENT_GUIDE.md** - Complete hosting instructions
4. **README.md** - This file

No installation, no build process, no dependencies to install.

## 📚 Features

- ✅ Sprint management with active/inactive status
- ✅ Test build tracking with status (To be tested, In-progress, Completed, Defects)
- ✅ Release management
- ✅ Story points calculation
- ✅ Team member and project management
- ✅ Visual analytics with interactive charts
- ✅ Excel export/import (multi-sheet)
- ✅ Working days calculation (excludes weekends)
- ✅ Dashboard with real-time metrics
- ✅ Fully responsive design

## 💾 Data Storage

- All data stored in browser's localStorage
- No database required
- Works offline (after first load)
- Use Excel export for backups

## 🔧 Technical Details

- **File Type:** Single-page HTML application
- **Size:** 95KB
- **Dependencies:** Chart.js (CDN), SheetJS (CDN)
- **Browser Support:** Chrome, Firefox, Safari, Edge (modern versions)
- **Server Requirements:** None (static HTML only)

## 📖 Documentation

For detailed hosting instructions, see: **DEPLOYMENT_GUIDE.md**

## 🧪 Testing Locally

Before deploying, test locally:

```bash
# Python
python -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

Then open: http://localhost:8000/sprint-tracker.html

## 📝 Version

Current Version: v1.0.0
Last Updated: February 14, 2026

## 🎯 Quick Deployment Examples

## ⚠️ Important Notes

1. **Internet Required:** CDN libraries need internet (Chart.js, XLSX.js)
2. **HTTPS Recommended:** Use HTTPS in production
3. **Regular Backups:** Use Excel export feature
4. **Browser Data:** Data stored in browser localStorage

## 📞 Support

For questions or issues:
- Check DEPLOYMENT_GUIDE.md
- Check browser console (F12) for errors
- Review documentation files

## 🎉 Ready to Deploy!

Just upload `sprint-tracker.html` to any web server and you're done!
