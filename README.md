# 🚀 Electron Auto-Update Boilerplate

A complete, production-ready Electron application boilerplate demonstrating automatic update functionality using `electron-updater` and GitHub Releases. This boilerplate is specifically designed for macOS development and testing environments where code signing and notarization are disabled.

## ✨ Features

- **🔄 Automatic Updates**: Seamless auto-update functionality using `electron-updater`
- **📱 Modern UI**: Clean, responsive interface with update progress tracking
- **🛡️ Secure Architecture**: Context isolation and secure IPC communication
- **🏗️ Build Automation**: GitHub Actions workflow for automated builds and releases
- **📦 Universal Builds**: Support for both Intel and Apple Silicon Macs
- **🔧 Development Ready**: Hot reload and debugging tools included
- **📚 Comprehensive Documentation**: Extensive comments and setup guides

## 🏗️ Architecture Overview

### Main Process (`main.js`)
- **Application Lifecycle Management**: Handles app startup, window creation, and shutdown
- **Auto-Update Integration**: Configures and manages `electron-updater` functionality
- **Security Implementation**: Enforces security best practices and content policies
- **IPC Communication**: Secure communication bridge with renderer process

### Renderer Process (`renderer.js`)
- **Secure IPC Bridge**: Context-isolated communication with main process
- **UI State Management**: Handles update status display and user interactions
- **Progress Tracking**: Real-time download progress and status updates
- **User Experience**: Intuitive update flow with confirmation dialogs

### User Interface (`index.html`)
- **Responsive Design**: Mobile-friendly layout with modern CSS
- **Status Indicators**: Visual feedback for all update states
- **Progress Visualization**: Animated progress bars and status messages
- **Feature Showcase**: Demonstrates all auto-update capabilities

## 🚀 Quick Start

### Prerequisites

- **Node.js**: Version 18 or higher
- **npm**: Version 8 or higher
- **macOS**: For building and testing (macOS 10.15 or higher)
- **GitHub Account**: For hosting releases and auto-updates

### Installation

1. **Clone or Download** this boilerplate:
   ```bash
   git clone https://github.com/yourusername/electron-auto-update-boilerplate.git
   cd electron-auto-update-boilerplate
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Update Configuration**:
   - Edit `package.json` and replace `yourusername` with your GitHub username
   - Update the repository URL in the `repository` field
   - Modify the `build.publish` configuration with your repository details

4. **Run in Development Mode**:
   ```bash
   npm start
   ```

## 📋 Configuration Guide

### GitHub Repository Setup

1. **Create a New Repository** on GitHub for your Electron app
2. **Update package.json** with your repository information:
   ```json
   {
     "repository": {
       "type": "git",
       "url": "https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git"
     },
     "build": {
       "publish": [
         {
           "provider": "github",
           "owner": "YOUR_USERNAME",
           "repo": "YOUR_REPO_NAME"
         }
       ]
     }
   }
   ```

3. **Enable GitHub Actions** in your repository settings
4. **Set up GitHub Token** (automatic with `GITHUB_TOKEN` secret)

### Auto-Update Configuration

The auto-updater is configured in `main.js` with the following key settings:

```javascript
// Auto-updater configuration
autoUpdater.setFeedURL({
  provider: 'github',
  owner: 'yourusername',        // Your GitHub username
  repo: 'your-repo-name',       // Your repository name
  private: false                // Set to true for private repos
});

// Update behavior
autoUpdater.autoDownload = false;        // Ask user before downloading
autoUpdater.autoInstallOnAppQuit = true; // Install on app quit
```

## 🔨 Build and Release Process

### Local Development Build

```bash
# Build for current platform
npm run build

# Build without publishing
npm run dist

# Clean build artifacts
npm run clean
```

### Publishing Releases

1. **Update Version** in `package.json`:
   ```bash
   npm version patch  # or minor, major
   ```

2. **Create and Push Tag**:
   ```bash
   git push origin main
   git push origin --tags
   ```

3. **Automated Build**: GitHub Actions will automatically:
   - Build the application for macOS
   - Create distributable files (DMG, ZIP)
   - Generate update metadata (`latest-mac.yml`)
   - Create a GitHub release with all artifacts

### Manual Publishing

```bash
# Build and publish to GitHub releases
npm run publish
```

**Note**: Requires `GH_TOKEN` environment variable with GitHub personal access token.

## 🧪 Testing Auto-Updates

### Setting Up Test Environment

1. **Create Initial Release** (v1.0.0):
   ```bash
   # Set version to 1.0.0 in package.json
   npm run build
   # Upload dist files to GitHub release v1.0.0
   ```

2. **Install Test App**: Download and install the v1.0.0 DMG

3. **Create Update Release** (v1.0.1):
   ```bash
   # Update version to 1.0.1 in package.json
   npm run publish
   ```

4. **Test Update Flow**:
   - Launch the v1.0.0 app
   - Click "Check for Updates"
   - Follow the update process
   - Verify app restarts with v1.0.1

### Update Flow Testing Checklist

- [ ] App checks for updates on startup
- [ ] Manual update check works
- [ ] Update available notification appears
- [ ] Download progress is displayed
- [ ] Update installation prompts user
- [ ] App restarts and shows new version
- [ ] "No updates available" message when up-to-date

## 🔧 Development Guide

### Project Structure

```
electron-auto-update-boilerplate/
├── main.js                 # Main process (Electron app entry point)
├── renderer.js             # Renderer process (preload script)
├── index.html              # User interface
├── package.json            # Project configuration and dependencies
├── .gitignore             # Git ignore rules
├── README.md              # This documentation
├── .github/
│   └── workflows/
│       └── build-and-release.yml  # GitHub Actions workflow
└── dist/                  # Build output (generated)
    ├── *.dmg             # macOS installer
    ├── *.zip             # Update packages
    └── latest-mac.yml    # Update metadata
```

### Key Dependencies

- **electron**: The Electron framework
- **electron-updater**: Auto-update functionality
- **electron-builder**: Application packaging and building

### Security Features

- **Context Isolation**: Enabled for secure renderer process
- **Node Integration**: Disabled in renderer for security
- **Content Security Policy**: Prevents XSS attacks
- **Secure IPC**: All communication through contextBridge API

### Debugging

1. **Enable Developer Tools**:
   ```javascript
   // In main.js (development mode)
   mainWindow.webContents.openDevTools();
   ```

2. **Update Logs**:
   ```javascript
   // Auto-updater logs are available in:
   // ~/Library/Logs/your-app-name/main.log
   ```

3. **Console Debugging**:
   - Main process logs appear in terminal
   - Renderer process logs appear in DevTools console

## 🚨 Production Considerations

### Code Signing (Disabled in Test Environment)

For production deployment, you'll need:

1. **Apple Developer Account** ($99/year)
2. **Developer ID Certificate** for code signing
3. **App-Specific Password** for notarization
4. **Notarization Process** for macOS Gatekeeper

### Security Hardening

1. **Enable Code Signing**:
   ```json
   {
     "build": {
       "mac": {
         "identity": "Developer ID Application: Your Name",
         "hardenedRuntime": true,
         "gatekeeperAssess": false,
         "entitlements": "build/entitlements.mac.plist"
       }
     }
   }
   ```

2. **Content Security Policy**:
   ```html
   <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline';">
   ```

3. **Update Server Security**:
   - Use HTTPS for all update communications
   - Implement signature verification
   - Use private repositories for sensitive apps

### Performance Optimization

1. **Bundle Size Reduction**:
   - Exclude unnecessary files from build
   - Use `asar` packaging for better performance
   - Implement lazy loading for large dependencies

2. **Update Efficiency**:
   - Use differential updates for smaller downloads
   - Implement update caching
   - Schedule updates during low-usage periods

## 🐛 Troubleshooting

### Common Issues

1. **"Update not available" when update exists**:
   - Check repository URL in package.json
   - Verify GitHub release is published (not draft)
   - Ensure version number is higher than current

2. **Download fails or hangs**:
   - Check internet connection
   - Verify GitHub release assets are accessible
   - Check for firewall or proxy issues

3. **App won't start after update**:
   - Check for file permission issues
   - Verify app signature (if code signing enabled)
   - Check for corrupted download

4. **GitHub Actions build fails**:
   - Verify Node.js version compatibility
   - Check for missing dependencies
   - Review build logs for specific errors

### Debug Commands

```bash
# Check current version
node -p "require('./package.json').version"

# Verify electron-updater configuration
node -e "console.log(require('./package.json').build.publish)"

# Test GitHub API access
curl -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/repos/USERNAME/REPO/releases/latest
```

## 📚 Additional Resources

### Documentation
- [Electron Documentation](https://www.electronjs.org/docs)
- [electron-updater Documentation](https://www.electron.build/auto-update)
- [electron-builder Documentation](https://www.electron.build/)

### Tutorials
- [Electron Security Best Practices](https://www.electronjs.org/docs/tutorial/security)
- [Code Signing for macOS](https://www.electron.build/code-signing)
- [GitHub Actions for Electron](https://www.electron.build/multi-platform-build)

### Community
- [Electron Discord](https://discord.gg/electron)
- [GitHub Discussions](https://github.com/electron/electron/discussions)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/electron)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Development Setup

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- [Electron Team](https://github.com/electron/electron) for the amazing framework
- [electron-builder](https://github.com/electron-userland/electron-builder) for build tools
- [electron-updater](https://github.com/electron-userland/electron-builder/tree/master/packages/electron-updater) for auto-update functionality

---

**Built with ❤️ for the Electron community**

For questions or support, please open an issue on GitHub or reach out to the community resources listed above.

