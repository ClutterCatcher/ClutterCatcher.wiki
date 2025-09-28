# 🛠️ ClutterCatcher Setup Guide

> **Complete installation and configuration guide for all platforms**

## 📋 Table of Contents

- [System Requirements](#-system-requirements)
- [Quick Start](#-quick-start)
- [Installation Methods](#-installation-methods)
- [HTTPS Configuration](#-https-configuration)
- [Mobile Access Setup](#-mobile-access-setup)
- [Advanced Configuration](#-advanced-configuration)
- [Troubleshooting](#-troubleshooting)
- [Performance Optimization](#-performance-optimization)

## 💻 System Requirements

### Minimum Requirements
- **OS**: Windows 10, macOS 10.14, Ubuntu 18.04+ (or any Linux with Node.js support)
- **Node.js**: v16.0.0 or higher
- **RAM**: 512MB available memory
- **Storage**: 100MB free space (plus your database size)
- **Network**: Local network access for mobile devices

### Recommended Requirements
- **Node.js**: v18+ (LTS recommended)
- **RAM**: 1GB+ available memory for larger databases
- **Storage**: 1GB+ for backups and certificates
- **SSD**: For faster database operations with 1000+ items

### Mobile Requirements
- **iOS**: Safari 12+ or Chrome 80+
- **Android**: Chrome 80+ or Firefox 85+
- **Camera**: Rear-facing camera for QR scanning
- **HTTPS**: Required for camera access (auto-configured)

## 🚀 Quick Start

### 1. Download and Install

```bash
# Method 1: Clone from GitHub
git clone https://github.com/ClutterCatcher/ClutterCatcher.git
cd ClutterCatcher
npm install

# Method 2: Download ZIP and extract
# Then run:
npm install
```

### 2. Start ClutterCatcher

```bash
# Basic web server
npm start

# Or desktop application
npm run electron
```

### 3. Access the Application

- **Local Access**: `http://localhost:3000`
- **Network Access**: `http://[YOUR-IP]:3000`
- **Desktop App**: Automatically opens

**🎉 You're ready to start organizing!**

## 📱 Installation Methods

### Method 1: Web Application (Recommended)

Perfect for most users who want to access ClutterCatcher from any device.

```bash
# 1. Install dependencies
npm install

# 2. Start the server
npm start

# 3. Open your browser
# Desktop: http://localhost:3000
# Mobile: http://[YOUR-IP]:3000
```

**Pros**: Cross-platform, easy mobile access, lightweight
**Cons**: Requires browser, no system tray integration

### Method 2: Desktop Application

Best for users who want a dedicated app with system tray integration.

```bash
# 1. Install dependencies (including Electron)
npm install

# 2. Start desktop app
npm run electron
```

**Pros**: Native feel, system tray, auto-start options, integrated backups
**Cons**: Larger download, desktop-only

### Method 3: Docker Deployment

Ideal for advanced users or server deployments.

```bash
# 1. Quick start with Docker
docker run -d \
  --name cluttercatcher \
  -p 3000:3000 \
  -p 3443:3443 \
  -v cluttercatcher-data:/app/data \
  cluttercatcher/app:latest

# 2. Or use Docker Compose
curl -O https://raw.githubusercontent.com/ClutterCatcher/ClutterCatcher/main/docker-compose.yml
docker-compose up -d
```

**Pros**: Isolated environment, easy upgrades, server deployment
**Cons**: Requires Docker knowledge, additional overhead

### Method 4: Portable Installation

For users who want to run ClutterCatcher from a USB drive.

```bash
# 1. Download portable package
curl -L https://github.com/ClutterCatcher/ClutterCatcher/releases/latest/download/cluttercatcher-portable.zip -o portable.zip

# 2. Extract to USB drive
unzip portable.zip -d /path/to/usb

# 3. Run from USB
cd /path/to/usb/cluttercatcher
./start.bat  # Windows
./start.sh   # macOS/Linux
```

## 🔒 HTTPS Configuration

HTTPS is required for mobile camera access. ClutterCatcher provides multiple automated methods.

### Automatic Certificate Generation

```bash
# Method 1: NPM script (recommended)
npm run cert

# Method 2: PowerShell script (Windows)
.\setup-certificates.ps1

# Method 3: Manual certificate script
node generate-cert.js
```

### Manual OpenSSL Setup

If automatic generation fails:

```bash
# 1. Create certificates directory
mkdir certificates

# 2. Generate private key
openssl genrsa -out certificates/server.key 2048

# 3. Generate certificate
openssl req -new -x509 -key certificates/server.key \
  -out certificates/server.cert -days 365 \
  -subj "/CN=ClutterCatcher/C=US/ST=State/L=City/O=Home"

# 4. Restart ClutterCatcher
npm start
```

### Certificate Verification

```bash
# Check if certificates exist
ls -la certificates/

# Test HTTPS access
curl -k https://localhost:3443

# View certificate details
openssl x509 -in certificates/server.cert -text -noout
```

## 📱 Mobile Access Setup

### Network Discovery

1. **Find your computer's IP address**:

```bash
# Windows
ipconfig | findstr IPv4

# macOS/Linux
ifconfig | grep inet | grep -v 127.0.0.1

# Or use the built-in display
npm run network-info
```

2. **Common IP patterns**:
   - Home networks: `192.168.1.X` or `192.168.0.X`
   - Office networks: `10.0.X.X` or `172.16.X.X`

### Mobile Browser Setup

1. **Connect mobile device to same WiFi network**
2. **Open mobile browser and visit**:
   - HTTP: `http://[YOUR-IP]:3000`
   - HTTPS: `https://[YOUR-IP]:3443` (for camera)

3. **Accept certificate warning** (HTTPS only):
   - Tap "Advanced" → "Proceed to [IP] (unsafe)"
   - This is normal for self-signed certificates

### QR Scanning Setup

**For camera access**, you MUST use HTTPS:

```bash
# 1. Generate certificates
npm run cert

# 2. Restart with HTTPS
npm start

# 3. Access from mobile
# https://[YOUR-IP]:3443
```

**Alternative**: Use manual QR entry if HTTPS isn't available.

### Add to Home Screen (PWA)

**iOS Safari**:
1. Visit your ClutterCatcher site
2. Tap Share button (📤)
3. Select "Add to Home Screen"
4. Tap "Add"

**Android Chrome**:
1. Visit your ClutterCatcher site
2. Tap menu (⋮)
3. Select "Add to Home screen"
4. Tap "Add"

## ⚙️ Advanced Configuration

### Environment Variables

Create a `.env` file for custom configuration:

```bash
# Server ports
PORT=3000
HTTPS_PORT=3443

# Database location
DB_PATH=./database.db

# Security settings
FORCE_HTTPS=false
CORS_ORIGIN=*

# Performance settings
MAX_ITEMS=10000
BACKUP_INTERVAL=24h

# Development settings
NODE_ENV=production
DEBUG_MODE=false
```

### Custom Categories

Add your own default categories by editing the server:

```javascript
// In server.js, modify defaultCategories array
const defaultCategories = [
    { name: 'Workshop', color: '#8B4513', icon: '🔨' },
    { name: 'Garden', color: '#228B22', icon: '🌱' },
    { name: 'Craft Room', color: '#FF69B4', icon: '✂️' },
    // Add more categories...
];
```

### Database Configuration

```bash
# Backup database
cp database.db database-backup-$(date +%Y%m%d).db

# Move database location
mv database.db /path/to/new/location/
export DB_PATH=/path/to/new/location/database.db

# Database maintenance
sqlite3 database.db "VACUUM;"
sqlite3 database.db "ANALYZE;"
```

### Network Security

```bash
# Restrict to specific IP range
export CORS_ORIGIN="http://192.168.1.*"

# Enable firewall rules (Windows)
netsh advfirewall firewall add rule name="ClutterCatcher" dir=in action=allow protocol=TCP localport=3000,3443

# Enable firewall rules (Linux)
sudo ufw allow 3000,3443/tcp
```

## 🔧 Troubleshooting

### Common Issues

#### Port Already in Use

```bash
# Find what's using the port
netstat -ano | findstr :3000

# Kill the process (Windows)
taskkill /PID [PID_NUMBER] /F

# Kill the process (macOS/Linux)
kill -9 $(lsof -t -i:3000)

# Use different port
export PORT=3001
npm start
```

#### Database Locked Error

```bash
# Stop all ClutterCatcher instances
taskkill /F /IM node.exe  # Windows
killall node              # macOS/Linux

# Restart ClutterCatcher
npm start
```

#### Camera Not Working

1. **Check HTTPS**: Camera requires HTTPS
2. **Check permissions**: Allow camera in browser
3. **Check network**: Ensure mobile is on same network
4. **Try different browser**: Chrome/Safari work best
5. **Use manual entry**: Fallback option available

#### Performance Issues

```bash
# Check database size
du -h database.db

# Optimize database
sqlite3 database.db "VACUUM; ANALYZE;"

# Check item count
sqlite3 database.db "SELECT COUNT(*) FROM items;"

# Enable performance monitoring
export DEBUG_MODE=true
npm start
```

### Advanced Diagnostics

```bash
# System information
npm run system-info

# Network connectivity test
npm run network-test

# Database health check
npm run db-check

# Certificate validation
npm run cert-check

# Complete diagnostic report
npm run diagnose
```

### Log Files

```bash
# View application logs
tail -f logs/app.log

# View error logs
tail -f logs/error.log

# View access logs
tail -f logs/access.log

# Clear logs
rm logs/*.log
```

## 🚀 Performance Optimization

### Database Optimization

```sql
-- Add indexes for better search performance
CREATE INDEX IF NOT EXISTS idx_items_category ON items(category);
CREATE INDEX IF NOT EXISTS idx_items_name ON items(name);
CREATE INDEX IF NOT EXISTS idx_items_qr_code ON items(qr_code);
CREATE INDEX IF NOT EXISTS idx_items_updated_at ON items(updated_at);
```

### Memory Optimization

```bash
# Set Node.js memory limit
export NODE_OPTIONS="--max-old-space-size=1024"

# For large databases (5000+ items)
export NODE_OPTIONS="--max-old-space-size=2048"
```

### Network Optimization

```javascript
// Enable gzip compression
app.use(compression());

// Enable caching
app.use(express.static('public', {
  maxAge: '1d',
  etag: true
}));

// Optimize images
npm run optimize-images
```

### Production Deployment

```bash
# Install PM2 for process management
npm install -g pm2

# Start with PM2
pm2 start ecosystem.config.js

# Enable auto-restart
pm2 startup
pm2 save

# Monitor performance
pm2 monit
```

## 🔄 Backup and Restore

### Automatic Backups

```bash
# Enable daily backups
export BACKUP_INTERVAL=24h
export BACKUP_PATH=./backups

# Manual backup
npm run backup

# Restore from backup
npm run restore -- backup-20241127.db
```

### Manual Backup

```bash
# Create backup directory
mkdir backups

# Copy database
cp database.db "backups/backup-$(date +%Y%m%d-%H%M%S).db"

# Copy certificates
cp -r certificates "backups/certificates-$(date +%Y%m%d)"

# Create complete backup
tar -czf "backups/complete-backup-$(date +%Y%m%d).tar.gz" \
  database.db certificates/ public/uploads/
```

## 🎯 Next Steps

Once you have ClutterCatcher running:

1. **[📚 Read the Getting Started Guide](../../wiki/Getting-Started)** - Learn how to create your first items
2. **[❓ Check the FAQ](../../wiki/FAQ)** - Common questions and answers  
3. **[💬 Join Discussions](../../discussions)** - Connect with other users
4. **[⭐ Star the Repository](../../)** - Show your support!

## 🆘 Still Need Help?

- **[📋 Create an Issue](../../issues/new/choose)** - Report bugs or request features
- **[💬 Start a Discussion](../../discussions)** - Ask questions or get help
- **[📧 Email Support](mailto:ClutterCatcher@icloud.com)** - Direct assistance
- **[📖 Wiki Documentation](../../wiki)** - Comprehensive guides

---

**Happy organizing! 🎯**