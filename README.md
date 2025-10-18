# Cursor IDE Setup Guide for macOS

A comprehensive guide to installing and setting up Cursor IDE on macOS for AI-powered coding.

## 🎯 What is Cursor?

Cursor is an AI-powered code editor built on VS Code, designed to enhance your coding experience with:
- **AI Chat Integration**: Get coding help directly in your editor
- **Code Generation**: Generate code from natural language descriptions
- **Smart Completions**: Context-aware code suggestions
- **Codebase Understanding**: AI that understands your entire project
- **VS Code Compatibility**: All your favorite VS Code extensions work

## 💻 System Requirements

### Minimum Requirements
- **macOS**: 10.15 Catalina or later
- **RAM**: 4GB (8GB+ recommended)
- **Storage**: 2GB free space
- **Processor**: Intel x64 or Apple Silicon (M1/M2/M3)

### Recommended Requirements
- **macOS**: 12.0 Monterey or later
- **RAM**: 16GB or more
- **Storage**: 5GB+ free space
- **Internet**: Stable connection for AI features

## 🚀 Installation Methods

### Method 1: Direct Download (Recommended)

1. **Visit the Official Website**
   ```
   https://cursor.sh
   ```

2. **Download for macOS**
   - Click "Download for Mac"
   - Choose your architecture:
     - **Apple Silicon** (M1/M2/M3): Download the ARM64 version
     - **Intel Macs**: Download the x64 version

3. **Install the Application**
   - Open the downloaded `.dmg` file
   - Drag Cursor to your Applications folder
   - Launch Cursor from Applications or Spotlight

### Method 2: Homebrew Installation

```bash
# Install Homebrew if you don't have it
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Cursor via Homebrew Cask
brew install --cask cursor
```

### Method 3: Command Line Download

```bash
# Create a downloads directory
mkdir -p ~/Downloads/cursor

# Download latest version (replace URL with current version)
curl -L "https://download.cursor.sh/Cursor-latest.dmg" -o ~/Downloads/cursor/Cursor.dmg

# Mount and install
hdiutil attach ~/Downloads/cursor/Cursor.dmg
cp -R "/Volumes/Cursor/Cursor.app" /Applications/
hdiutil detach "/Volumes/Cursor"
```

## ⚙️ Initial Setup

### First Launch

1. **Open Cursor**
   - Launch from Applications folder
   - If you see a security warning: `System Preferences → Security & Privacy → Allow`

2. **Sign In / Create Account**
   - Sign in with Google, GitHub, or create a new account
   - Free tier includes limited AI usage
   - Pro tier offers unlimited usage

3. **Choose Your Plan**
   - **Free**: Limited AI requests per month
   - **Pro ($20/month)**: Unlimited usage, priority support
   - **Business**: Team features and administration

### Import Existing Settings

#### From VS Code
```bash
# Cursor can automatically import VS Code settings
# When prompted, click "Import from VS Code"
# Or manually copy settings:

# VS Code settings location:
~/Library/Application Support/Code/User/settings.json

# Cursor settings location:
~/Library/Application Support/Cursor/User/settings.json
```

#### Manual Import
1. Open Cursor
2. `Cmd + Shift + P` → "Preferences: Open Settings (JSON)"
3. Copy your VS Code settings
4. Extensions will be automatically suggested for installation

## 🔧 Essential Configuration

### 1. Configure AI Features

```json
{
  "cursor.aiEnabled": true,
  "cursor.completionsEnabled": true,
  "cursor.chatEnabled": true,
  "cursor.privacyMode": false
}
```

### 2. Set Up Command Line Tool

```bash
# Add Cursor to PATH for command line usage
echo 'export PATH="/Applications/Cursor.app/Contents/Resources/app/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Now you can use 'cursor' command
cursor .  # Open current directory in Cursor
cursor myfile.js  # Open specific file
```

### 3. Essential Keybindings

| Action | Keybinding | Description |
|--------|------------|-------------|
| AI Chat | `Cmd + K` | Open AI chat panel |
| Generate Code | `Cmd + I` | Generate code inline |
| Command Palette | `Cmd + Shift + P` | Access all commands |
| Quick Open | `Cmd + P` | Quickly open files |
| Terminal | `Cmd + J` | Toggle integrated terminal |

### 4. Recommended Extensions

```bash
# Essential extensions for most developers
- Python (ms-python.python)
- JavaScript/TypeScript (built-in)
- Git Lens (eamodio.gitlens)
- Bracket Pair Colorizer (CoenraadS.bracket-pair-colorizer)
- Auto Rename Tag (formulahendry.auto-rename-tag)
- Live Server (ritwickdey.liveserver)
- REST Client (humao.rest-client)
```

## 🎛️ Advanced Configuration

### Performance Optimization

```json
{
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "editor.fontFamily": "'SF Mono', Menlo, Monaco, 'Courier New', monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 1.5,
  "workbench.colorTheme": "Default Dark+",
  "editor.minimap.enabled": true,
  "editor.wordWrap": "on"
}
```

### AI-Specific Settings

```json
{
  "cursor.aiModel": "gpt-4",
  "cursor.maxTokens": 4000,
  "cursor.temperature": 0.1,
  "cursor.includeContext": true,
  "cursor.respectGitignore": true,
  "cursor.privacyMode": false
}
```

### Custom Shortcuts

```json
{
  "key": "cmd+shift+a",
  "command": "cursor.askAI",
  "when": "editorTextFocus"
},
{
  "key": "cmd+shift+g",
  "command": "cursor.generateCode",
  "when": "editorTextFocus"
}
```

## 🔧 Troubleshooting

### Common Issues

#### 1. **Cursor Won't Launch**
```bash
# Check if app is in quarantine
xattr -d com.apple.quarantine /Applications/Cursor.app

# Reset Cursor preferences
rm -rf ~/Library/Application Support/Cursor
```

#### 2. **AI Features Not Working**
- Check internet connection
- Verify account status and plan limits
- Try signing out and back in
- Check firewall/proxy settings

#### 3. **Extensions Not Loading**
```bash
# Reset extension host
Cmd + Shift + P → "Developer: Reload Window"

# Or reinstall extensions
rm -rf ~/Library/Application Support/Cursor/CachedExtensions
```

#### 4. **Performance Issues**
```json
{
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/.git/objects/**": true,
    "**/.git/subtree-cache/**": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/bower_components": true,
    "**/*.code-search": true
  }
}
```

### System Integration

#### File Associations
```bash
# Set Cursor as default editor for code files
# System Preferences → Default Apps → Choose Cursor for:
- .js, .ts, .py, .html, .css, .json, .md files
```

#### Context Menu Integration
```bash
# Add "Open with Cursor" to Finder context menu
# Install via: https://github.com/Ji4n1ng/OpenInTerminal
```

## 💡 Pro Tips

### 1. **Maximize AI Effectiveness**
- Use descriptive comments before generating code
- Provide context about your project structure
- Ask specific questions rather than vague requests
- Use the chat feature for complex explanations

### 2. **Workspace Organization**
```bash
# Create project templates
mkdir -p ~/Development/templates
cursor ~/Development/templates/web-app
# Configure and save as template
```

### 3. **Keyboard Efficiency**
- Learn Cursor-specific shortcuts
- Customize keybindings for your workflow
- Use multi-cursor editing (`Cmd + D`)
- Master the command palette (`Cmd + Shift + P`)

### 4. **Version Control Integration**
```json
{
  "git.enableSmartCommit": true,
  "git.autofetch": true,
  "git.autofetchPeriod": 180,
  "git.confirmSync": false
}
```

## 🔄 Updates and Maintenance

### Auto-Updates
- Cursor updates automatically by default
- Manual check: `Help → Check for Updates`
- Disable auto-updates in settings if needed

### Backup Settings
```bash
# Backup your configuration
cp -r ~/Library/Application Support/Cursor/User ~/Desktop/cursor-backup

# Restore from backup
cp -r ~/Desktop/cursor-backup/* ~/Library/Application Support/Cursor/User/
```

## 📚 Learning Resources

### Official Documentation
- [Cursor Documentation](https://docs.cursor.sh)
- [Getting Started Guide](https://docs.cursor.sh/get-started)
- [AI Features Guide](https://docs.cursor.sh/features)

### Community Resources
- [Cursor Discord Community](https://discord.gg/cursor)
- [GitHub Discussions](https://github.com/getcursor/cursor/discussions)
- [YouTube Tutorials](https://youtube.com/results?search_query=cursor+ide+tutorial)

### Best Practices
- Start with simple AI requests
- Gradually explore advanced features
- Join the community for tips and tricks
- Keep your prompts clear and specific

## 🆘 Getting Help

### Support Channels
- **In-App**: `Help → Report Issue`
- **Email**: support@cursor.sh
- **Discord**: Community support and discussions
- **GitHub**: Bug reports and feature requests

### Before Contacting Support
1. Check this README for common solutions
2. Search existing GitHub issues
3. Try restarting Cursor
4. Check your account status and limits
5. Verify internet connectivity

---

## 🎉 Ready to Code!

You're now ready to experience AI-powered coding with Cursor! Start by:

1. **Opening a project**: `cursor your-project-folder`
2. **Trying the AI chat**: Press `Cmd + K` and ask a question
3. **Generating code**: Press `Cmd + I` and describe what you want
4. **Exploring features**: Use the command palette (`Cmd + Shift + P`)

**Happy coding with AI! 🚀**

---

*Last updated: October 2024*
*For the latest information, always check the [official Cursor website](https://cursor.sh)*