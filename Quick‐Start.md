# 🚀 Getting Started with ClutterCatcher

Welcome to ClutterCatcher! This guide will walk you through everything from installation to organizing your first items.

## 📋 Prerequisites

Before you begin, ensure you have:

- ✅ **Computer or Server**: Windows, Mac, or Linux
- ✅ **Node.js**: Version 14 or higher ([Download](https://nodejs.org))
- ✅ **Modern Browser**: Chrome, Firefox, Safari, or Edge
- ✅ **Smartphone**: For mobile scanning (optional but recommended)
- ✅ **Printer**: For printing QR labels (optional)

## 🔧 Installation

### Windows Quick Install

The easiest way on Windows:

```bash
# Download ClutterCatcher
git clone https://github.com/ClutterCatcher/ClutterCatcher.git

# Navigate to folder
cd ClutterCatcher

# Run automated setup
setup-cluttercatcher.bat
```

### Manual Installation (All Platforms)

```bash
# Clone the repository
git clone https://github.com/ClutterCatcher/ClutterCatcher.git
cd ClutterCatcher

# Install dependencies
npm install

# Start the server
npm start

# Open browser to
http://localhost:3000
```

## 📱 First-Time Setup

### Step 1: Access ClutterCatcher

1. Open your browser
2. Navigate to `http://localhost:3000`
3. You'll see the welcome screen

### Step 2: Understanding the Interface

**Main Dashboard**
- **Add Item** button - Create new trackable items
- **Categories** sidebar - Filter by category
- **Search** bar - Find items quickly
- **Item Grid** - View all your items

### Step 3: Create Your First Item

1. Click **"Add New Item"** button
2. Fill in the details:
   - **Name**: What you're organizing (e.g., "Holiday Decorations")
   - **Category**: Choose from dropdown (e.g., "Storage")
   - **Location**: Where it's stored (e.g., "Attic - Left Corner")
   - **Description**: What's inside (e.g., "Christmas lights, ornaments, tree topper")
   - **Notes**: Any special info (e.g., "Fragile items on top")
3. Click **"Create Item"**
4. Your QR code is generated automatically!

### Step 4: Print Your QR Code

1. Click the **Print** icon on your new item
2. Choose your printer
3. Print on regular paper or label stock
4. Stick the QR code on your storage box

### Step 5: Test Scanning

1. Open ClutterCatcher on your phone browser
2. Click **"Scan QR"** button
3. Allow camera permissions when prompted
4. Point at your printed QR code
5. Item details appear instantly!

## 📱 Mobile Setup

### Accessing from Your Phone

1. Find your computer's IP address:
   - Windows: Run `ipconfig` in Command Prompt
   - Mac/Linux: Run `ifconfig` in Terminal
   
2. On your phone's browser, go to:
   ```
   http://[YOUR-COMPUTER-IP]:3000
   ```
   Example: `http://192.168.1.100:3000`

3. Bookmark for easy access!

### Creating a Home Screen App

#### iPhone (iOS)
1. Open Safari
2. Navigate to ClutterCatcher
3. Tap Share button
4. Select "Add to Home Screen"
5. Name it "ClutterCatcher"

#### Android
1. Open Chrome
2. Navigate to ClutterCatcher
3. Tap menu (3 dots)
4. Select "Add to Home screen"
5. Name it "ClutterCatcher"

## 🏠 Organization Tips

### Recommended Categories

**Default Categories:**
- 🏠 **Household** - Everyday items
- 📦 **Storage** - Seasonal/archived items
- 🔧 **Garage** - Tools and equipment
- 🎄 **Holiday** - Decorations by season
- 👔 **Clothing** - Seasonal wardrobes
- 📚 **Documents** - Important papers
- 🎮 **Electronics** - Cables, devices
- 🎨 **Crafts** - Supplies and projects

### Labeling Best Practices

1. **Be Specific**: "Christmas Lights - Outdoor" not just "Lights"
2. **Include Dates**: "Tax Documents 2024"
3. **Note Conditions**: "Fragile" or "Keep Dry"
4. **List Key Items**: Helps with searching later
5. **Update Regularly**: Keep descriptions current

## 🔍 Using Search Effectively

### Search Tips
- Search works across all fields (name, description, notes)
- Use partial words: "chris" finds "Christmas"
- Combine with categories for precision
- Search is instant as you type

### Example Searches
- "holiday" - Find all holiday items
- "2024" - Find items from 2024
- "fragile" - Find delicate items
- "attic" - Find everything in attic

## 🛠️ Troubleshooting Common Issues

### Can't Access from Phone?
- Ensure both devices on same network
- Check firewall isn't blocking port 3000
- Try using computer's IP instead of localhost

### Camera Won't Work?
- Must use HTTPS for remote scanning
- Check browser camera permissions
- Try different browser if issues persist

### QR Code Won't Scan?
- Ensure good lighting
- Hold phone steady
- Clean camera lens
- Make QR code larger when printing

## 📊 Sample Use Cases

### Moving House
1. Pack boxes with items
2. Create item for each box
3. List contents in description
4. Stick QR on outside
5. Scan to know what's inside without opening!

### Garage Organization
1. Sort tools into bins
2. Create item per bin
3. List tools in each
4. Mount QR codes on bins
5. Find tools instantly!

### Document Storage
1. File documents in folders
2. Create item per folder
3. List document types
4. Add date ranges
5. Find paperwork fast!

## 🎯 Next Steps

Now that you're set up:

1. **Create 5-10 items** to get comfortable
2. **Try different categories** to organize
3. **Test mobile scanning** around your home
4. **Read [Advanced Features](Advanced-Features)** when ready
5. **Join [Community](https://github.com/ClutterCatcher/discussions)** for tips!

## 💡 Pro Tips

- 🎨 **Color-code labels** by category when printing
- 📅 **Add "review date"** in notes for rotating stock
- 📸 **Include photo links** in descriptions
- 🔄 **Export database** weekly for backups
- 📱 **Set up HTTPS** for better mobile experience

## 🆘 Need More Help?

- 📖 Read the [FAQ](FAQ)
- 💬 Ask in [Discussions](https://github.com/ClutterCatcher/discussions)
- 🐛 Report [Issues](https://github.com/ClutterCatcher/issues)
- 📧 Email support@cluttercatcher.com

---

**Ready to organize? Let's catch that clutter! 📦✨**

[← Back to Wiki Home](Home) | [Next: Creating Items →](Creating-Items)