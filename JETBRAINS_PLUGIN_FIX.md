# JetBrains Plugin Initialization Fix

## Problem
The JetBrains "Kilo Code" plugin was getting stuck at "Kilo Code is initializing" during startup and never completing initialization.

## Quick Fix

### 1. Edit Configuration File
Navigate to: `jetbrains/plugin/src/main/resources/ai/kilocode/jetbrains/plugin/config/plugin.properties`

Change this line:
```properties
debug.mode=idea
```

To this:
```properties
debug.mode=none
```

### 2. Run the Plugin
```bash
cd jetbrains/plugin
./gradlew runIde
```

**That's it!** The plugin should now initialize successfully and show the UI.

---

## Detailed Technical Information

### Root Cause
The issue was caused by debug mode attempting to use a complex `PersistentProtocol` for communication with an extension host debug server on port 51234. This protocol requires:
- Bidirectional message handshake
- Message acknowledgments and keep-alives
- Complex framing and buffering

When no debug server was available, the handshake would fail and the plugin would hang indefinitely.

### Solution Details
Normal mode (`debug.mode=none`) uses a simpler, more reliable communication protocol that:
- Starts the extension process directly
- Uses straightforward socket communication
- Doesn't require complex protocol handshakes
- Works reliably in production environments

### Files Modified
- `jetbrains/plugin/src/main/resources/ai/kilocode/jetbrains/plugin/config/plugin.properties`

### Key Code Locations
- **Plugin initialization**: `WecoderPlugin.kt` lines 308-318
- **Socket server**: `ExtensionSocketServer.kt`
- **Extension host manager**: `ExtensionHostManager.kt`

---

## Verification

### Success Indicators
When the fix is working correctly, you should see:
1. ✅ No "connection refused on port 51234" errors
2. ✅ "ToolWindow icons should be 13x13" warning (indicates UI is loading)
3. ✅ Extension process starts without hanging
4. ✅ Plugin UI appears in IntelliJ IDEA

### Common Warnings (Safe to Ignore)
- `GradleJvmSupportMatrix` errors - These are IntelliJ platform issues, not plugin issues
- Tool window icon size warnings - Cosmetic only, doesn't affect functionality
- Missing bundled shared index warnings - Normal IntelliJ behavior

---

## Optional: Full Functionality Setup

If the plugin loads but some features (like chat) don't work completely, you may need to build native modules:

```bash
# From the project root
pnpm jetbrains:build
```

This compiles native dependencies like `native-watchdog` that may be required for full functionality.

---

## Troubleshooting

### Plugin Still Hangs
- Verify the config file change was saved
- Check that `debug.mode=none` (not `debug.mode=idea`)
- Restart the IDE completely

### Build Errors
- Ensure you're using Node.js 20.19.2: `nvm use 20.19.2`
- Run `pnpm install` to ensure dependencies are installed

### Connection Errors
- If you see port 51234 connection errors, the config file wasn't updated correctly
- Double-check the file path and content

---

## Background: Debug vs Normal Mode

### Debug Mode (Problematic)
```
Plugin → Connect to 127.0.0.1:51234 → PersistentProtocol → Complex Handshake → HANGS
```

### Normal Mode (Working)
```
Plugin → Start Extension Process → Simple Socket → Direct Communication → SUCCESS
```

The fix essentially switches from the complex debug communication path to the simpler, more reliable production path.

---

## Summary

**Problem**: Plugin initialization hanging at "Kilo Code is initializing"
**Cause**: Debug mode using complex protocol that fails without debug server
**Solution**: Switch to normal mode with `debug.mode=none`
**Result**: Plugin initializes successfully and displays UI

This is a one-line configuration change that resolves the core initialization issue.