# ❓ Frequently Asked Questions (FAQ)

## 🏠 General Questions

### What is ClutterCatcher?
ClutterCatcher is a home organization system that uses QR codes to track and identify stored items. Stick a QR code on any box or container, scan it with your phone, and instantly know what's inside without opening it!

### Is ClutterCatcher free?
Yes! ClutterCatcher is 100% free and open-source under the MIT license. You can use it personally or commercially without any fees.

### Do I need internet access?
ClutterCatcher runs locally on your network. You need internet only for initial download. After setup, it works entirely on your local network.

### How many items can I track?
Unlimited! The system is tested with 5,000+ items. Performance may slow slightly above 10,000 items due to SQLite limitations.

### Can multiple people use it?
Currently, ClutterCatcher is single-user on a local network. Anyone on your network can access it. Multi-user support with accounts is planned for v2.0.

---

## 🔧 Installation Questions

### What are the system requirements?
- **Operating System**: Windows, Mac, or Linux
- **Node.js**: Version 14 or higher
- **Browser**: Chrome, Firefox, Safari, or Edge (modern versions)
- **Storage**: ~100MB for application + database

### How do I update ClutterCatcher?
```bash
git pull origin main
npm install
# Restart the server
```
Your database remains intact during updates.

### Can I run this on a Raspberry Pi?
Yes! ClutterCatcher works great on Raspberry Pi. Install Node.js first, then follow standard installation.

### Can I access it from outside my home?
Not recommended without proper security setup. For remote access, use VPN to connect to your home network.

---

## 📱 Mobile & Scanning Questions

### Why doesn't the camera work on my phone?
Common solutions:
1. **Use HTTPS**: Browsers require HTTPS for camera access (except localhost)
2. **Check permissions**: Allow camera access in browser settings
3. **Update browser**: Ensure you're using a modern browser version

### Can I use this without a smartphone?
Yes! You can:
- Create and manage items from any computer
- Print QR codes for reference
- Use a USB QR scanner (acts like keyboard input)

### Do I need special QR code stickers?
No, you can print on regular paper and tape them on. For durability, we recommend:
- Weatherproof label stock for outdoor items
- Clear packing tape over paper labels
- Laminated labels for long-term use

### Can I scan multiple QR codes at once?
Currently, no. Scan one QR code at a time for accurate results. Bulk scanning is on the roadmap.

---

## 🎨 Usage Questions

### Can I customize categories?
Yes! You can:
- Use 15 default categories
- Create unlimited custom categories
- Add emojis to category names
- Delete unused custom categories

### Can I add photos to items?
Not directly (yet). Current workarounds:
- Add image URLs in description
- Use cloud storage links (Google Drive, Dropbox)
- Photo support planned for v1.2.0

### How do I backup my data?
Manual backup:
```bash
# Copy the database file
cp database.db backup_[date].db
```
Automatic backup feature coming in v1.1.0.

### Can I import existing inventory?
Not yet. You can:
- Manually enter items
- Use the test data generator for bulk testing
- CSV import planned for v1.1.0

### Can I export my data?
Currently, you can:
- Copy the SQLite database
- Use SQL tools to export to CSV
- Built-in export coming in v1.1.0

---

## 🖨️ Printing Questions

### What size should QR codes be?
Recommended sizes:
- **Minimum**: 1 inch x 1 inch
- **Standard**: 2 inches x 2 inches
- **Large items**: 3 inches x 3 inches

### Can I customize QR code appearance?
Not currently. The QR codes are black and white for maximum compatibility. Custom designs planned for future.

### How do I print multiple QR codes?
Current process:
1. Print each item individually
2. Use browser's print dialog to adjust size
3. Bulk printing feature coming in v1.1.0

### What if my QR code gets damaged?
You can:
1. Reprint from the item's page
2. QR codes are linked to items, not physical stickers
3. Create a new item if completely lost

---

## 🔧 Technical Questions

### Is my data secure?
- Data stored locally on your computer
- No cloud transmission
- Use HTTPS for encrypted connections
- Add password protection to your network

### Can I modify the code?
Yes! It's open source. You can:
- Customize appearance
- Add features
- Submit pull requests
- Fork for your own version

### What database does it use?
SQLite3 - a lightweight, file-based database perfect for home use.

### Can I migrate to a different database?
The code is modular. With programming knowledge, you can modify to use:
- PostgreSQL
- MySQL
- MongoDB

### Where are QR codes stored?
QR codes are generated dynamically, not stored. Only the unique code string is saved in the database.

---

## ⚠️ Troubleshooting Questions

### Server won't start
Check:
1. Port 3000 isn't in use
2. Node.js is installed correctly
3. Dependencies installed (`npm install`)
4. No antivirus blocking

### Lost access after computer restart
- Server doesn't auto-start
- Run `npm start` or `start-cluttercatcher.bat`
- Consider setting up as system service

### Database seems corrupted
```bash
# Check database integrity
sqlite3 database.db "PRAGMA integrity_check;"

# Restore from backup if needed
cp backup.db database.db
```

### Browser says "Site can't be reached"
- Check server is running
- Verify correct IP address
- Check firewall settings
- Ensure same network

---

## 🚀 Feature Requests

### Will you add [feature]?
Check our [roadmap](https://github.com/ClutterCatcher/projects). If not listed:
1. Search existing [issues](https://github.com/ClutterCatcher/issues)
2. Create feature request if new
3. Vote on existing requests

### Can I contribute features?
Absolutely! See [Contributing Guide](CONTRIBUTING.md):
1. Fork repository
2. Create feature branch
3. Submit pull request
4. Join discussions

### When is the next version?
- **v1.1.0**: Q2 2025 (backup, bulk ops, dark mode)
- **v2.0.0**: Q4 2025 (cloud sync, multi-user)

---

## 💡 Tips & Best Practices

### Organization Tips
- Use consistent naming schemes
- Include dates for time-sensitive items
- List key items in descriptions
- Update when contents change

### Performance Tips
- Keep under 5,000 items for best speed
- Use categories to filter large lists
- Regular database cleanup
- Close unused browser tabs

### Security Tips
- Use HTTPS for mobile scanning
- Keep server computer updated
- Regular backups
- Don't expose to internet without VPN

---

## 🆘 Still Need Help?

- 💬 **[Community Forum](https://github.com/ClutterCatcher/discussions)** - Ask the community
- 🐛 **[Issue Tracker](https://github.com/ClutterCatcher/issues)** - Report bugs
- 📧 **[Email Support](mailto:support@cluttercatcher.com)** - Direct assistance
- 📺 **[Video Tutorials](https://youtube.com/cluttercatcher)** - Visual guides

---

**Can't find your answer? [Ask in Discussions](https://github.com/ClutterCatcher/discussions/new) →**

[← Back to Wiki](Home) | [Troubleshooting Guide →](Troubleshooting)