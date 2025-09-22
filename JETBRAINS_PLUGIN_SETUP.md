---
title: JetBrains Plugin Complete Setup Guide
description: Complete guide for setting up and running the Kilo Code JetBrains plugin from scratch
author: Development Team
date: 2025-09-21
version: 1.0
---

# JetBrains Plugin Complete Setup Guide

## Overview

This document provides a complete guide for setting up and running the Kilo Code JetBrains plugin from the beginning, including all prerequisites, troubleshooting steps, and the critical fix for the initialization hanging issue.

## Prerequisites

### System Requirements
- **Operating System**: macOS, Linux, or Windows
- **Java**: JDK 17 or higher
- **Node.js**: Version 20.19.2 (required)
- **PNPM**: Version 8.0+ (package manager)
- **Git**: For cloning the repository
- **IntelliJ IDEA**: For testing the plugin

### Tool Installation

#### 1. Install Node.js 20.19.2
```bash
# Using NVM (recommended)
nvm install 20.19.2
nvm use 20.19.2

# Verify installation
node --version  # Should output: v20.19.2
```

#### 2. Install PNPM
```bash
npm install -g pnpm@latest

# Verify installation
pnpm --version
```

#### 3. Verify Java Installation
```bash
java --version  # Should be JDK 17+
```

## Project Setup

### 1. Clone Repository
```bash
git clone <repository-url>
cd kilocode
```

### 2. Install Dependencies
```bash
# Install all project dependencies
pnpm install

# This will install dependencies for all packages including the JetBrains plugin
```

### 3. Build Prerequisites
```bash
# Build required packages
pnpm jetbrains:build

# This compiles:
# - Native modules (like native-watchdog)
# - Required dependencies
# - JetBrains plugin resources
```

## Critical Configuration Fix

### Problem
The plugin gets stuck at "Kilo Code is initializing" due to debug mode configuration.

### Solution
**File**: `jetbrains/plugin/src/main/resources/ai/kilocode/jetbrains/plugin/config/plugin.properties`

**Change this:**
```properties
debug.mode=idea
debug.resource=/Users/epilogue/Desktop/kilocode/jetbrains/plugin/../resources
```

**To this:**
```properties
debug.mode=none
debug.resource=/Users/epilogue/Desktop/kilocode/jetbrains/plugin/../resources
```

### Why This Fix is Critical
- **Debug Mode (`idea`)**: Attempts complex protocol with debug server on port 51234
- **Normal Mode (`none`)**: Uses simple, reliable communication protocol
- **Result**: Plugin initializes successfully instead of hanging

## Running the Plugin

### 1. Navigate to Plugin Directory
```bash
cd jetbrains/plugin
```

### 2. Run the Plugin
```bash
./gradlew runIde

# Alternative with specific debug mode
./gradlew runIde -PdebugMode=none
```

### 3. Expected Output
```
> Configure project :
> Task :generateConfigProperties
Configuration file generated: .../plugin.properties
> Task :runIde
CompileCommand: exclude com/intellij/openapi/vfs/impl/FilePartNodeRoot.trieDescend bool exclude = true
```

## Verification Steps

### Success Indicators
When the plugin is working correctly, you should see:

1. **✅ No Connection Errors**
   - No "connection refused on port 51234" messages
   - No protocol handshake failures

2. **✅ Tool Window Creation**
   ```
   WARN - ToolWindow icons should be 13x13, but got: 16x16.
   Please fix ToolWindow (ID: Kilo Code)
   ```
   This warning indicates the UI is loading successfully.

3. **✅ Extension Process Starting**
   ```
   WARN - FileRPCProtocolLogger not enabled
   ```
   This shows the extension runtime is initializing.

4. **✅ Plugin UI Appears**
   - Kilo Code tool window visible in IntelliJ
   - Plugin no longer stuck at "initializing" screen

### Common Non-Critical Warnings (Safe to Ignore)
```
SEVERE - Cannot init component state (GradleJvmSupportMatrix)
WARN - Bundled shared index is not found
WARN - Path does not exist, skip: /opt/homebrew/bin
```
These are IntelliJ platform issues, not plugin-specific problems.

## Troubleshooting

### Plugin Still Hangs at "Initializing"

#### Check Configuration
```bash
cat jetbrains/plugin/src/main/resources/ai/kilocode/jetbrains/plugin/config/plugin.properties
```
**Expected output:**
```
debug.mode=none
debug.resource=...
```

#### Verify Node.js Version
```bash
node --version  # Must be v20.19.2
nvm use 20.19.2  # Switch if needed
```

#### Clean and Rebuild
```bash
# Clean previous builds
./gradlew clean

# Rebuild with fresh configuration
./gradlew runIde
```

### Connection Errors (Port 51234)

If you see:
```
connection refused on port 51234
```

**Root Cause**: Configuration still set to debug mode

**Solution**:
1. Double-check the config file change
2. Ensure `debug.mode=none` (not `debug.mode=idea`)
3. Restart the IDE completely

### Build Failures

#### Missing Dependencies
```bash
# Reinstall dependencies
rm -rf node_modules
pnpm install
```

#### Native Module Issues
```bash
# Rebuild native modules
pnpm jetbrains:build

# Or rebuild specific modules
cd "build/idea-sandbox/plugins/Kilo Code/node_modules/native-watchdog"
npm rebuild
```

### Extension Process Errors

If you see:
```
Cannot find module './build/Release/watchdog'
```

**Solution**:
```bash
# Build native modules
pnpm jetbrains:build

# This compiles the native watchdog module
```

## Development Workflow

### Normal Development Cycle
1. Make code changes
2. Run `./gradlew runIde`
3. Test in IntelliJ sandbox
4. Iterate

### Debug Mode (Advanced)
Only use debug mode if you need to attach a debugger:

1. Set `debug.mode=idea` in config
2. Start debug server: `node jetbrains-extension-host-proper.js`
3. Run `./gradlew runIde -PdebugMode=idea`

**Note**: Debug mode requires additional setup and is not needed for normal development.

## Architecture Overview

### Plugin Components
```
JetBrains Plugin
├── WecoderPlugin.kt (Main plugin class)
├── ExtensionSocketServer.kt (Communication layer)
├── ExtensionHostManager.kt (Process management)
├── ExtensionProcessManager.kt (Extension lifecycle)
└── UI Components (Tool windows, etc.)
```

### Communication Flow
```
Normal Mode:
Plugin → Socket Server → Extension Process → Node.js Runtime → Extensions

Debug Mode:
Plugin → Debug Server (Port 51234) → Complex Protocol → Extension Process
```

### Key Files
- **Configuration**: `plugin.properties`
- **Main Plugin**: `WecoderPlugin.kt`
- **Socket Management**: `ExtensionSocketServer.kt`
- **Process Management**: `ExtensionHostManager.kt`

## Testing the Setup

### Basic Functionality Test
1. Plugin loads without hanging ✅
2. Tool window appears ✅
3. No critical errors in logs ✅

### Full Functionality Test
1. Chat interface loads ✅
2. Extension commands work ✅
3. File operations function ✅

## Common Commands Reference

### Development Commands
```bash
# Start plugin development environment
./gradlew runIde

# Clean build
./gradlew clean

# Build all components
pnpm jetbrains:build

# Install dependencies
pnpm install
```

### Debugging Commands
```bash
# Check configuration
cat jetbrains/plugin/src/main/resources/ai/kilocode/jetbrains/plugin/config/plugin.properties

# Check Node.js version
node --version

# Check running processes
ps aux | grep java
```

### Environment Commands
```bash
# Switch Node.js version
nvm use 20.19.2

# Update PNPM
npm install -g pnpm@latest

# Check project status
git status
```

## Security Considerations

### Development Environment
- Plugin runs in IntelliJ sandbox environment
- Network connections limited to localhost
- No external API calls in development mode

### Configuration Files
- Keep debug mode disabled (`debug.mode=none`) for security
- Don't commit sensitive configuration changes
- Use environment-specific configurations

## Performance Optimization

### Build Performance
```bash
# Use Gradle daemon for faster builds
./gradlew --daemon runIde

# Parallel builds
./gradlew --parallel build
```

### Runtime Performance
- Normal mode is faster than debug mode
- Native modules improve performance
- Clean builds when facing issues

## Summary

### Quick Setup Checklist
- [ ] Install Node.js 20.19.2
- [ ] Install PNPM
- [ ] Clone repository
- [ ] Run `pnpm install`
- [ ] **Change `debug.mode=idea` to `debug.mode=none`**
- [ ] Run `./gradlew runIde`
- [ ] Verify plugin loads and UI appears

### Key Success Factors
1. **Correct Node.js version** (20.19.2)
2. **Configuration fix** (`debug.mode=none`)
3. **Clean dependency installation**
4. **Proper build process**

The most critical step is the configuration change from debug mode to normal mode, which resolves the initialization hanging issue and allows the plugin to work correctly.

## Support

### Log Locations
- **IntelliJ Logs**: Check IDE log files for detailed error information
- **Plugin Logs**: Available in IntelliJ's Event Log window
- **Build Logs**: Gradle output shows compilation issues

### Getting Help
- Check this documentation first
- Review log files for specific errors
- Ensure all prerequisites are met
- Verify configuration changes are applied

---

*This documentation covers the complete setup process for the Kilo Code JetBrains plugin, with special attention to the critical initialization fix that resolves the hanging issue.*