# Copy Listener

A lightweight Windows utility that provides visual feedback when content is successfully copied to the clipboard, eliminating the need to press Ctrl+C multiple times to ensure your selection was copied.

## 🎯 Features

- **Visual Feedback**: Shows a success notification when content is copied to clipboard
- **Smart Detection**: Only triggers when text, files, or folders are actually selected
- **Non-Intrusive**: Minimal impact on system performance
- **Easy Control**: Simple keyboard shortcut to disable/enable the listener
- **Startup Integration**: Can be configured to run automatically on system startup

## 📋 Requirements

- Windows operating system
- No additional dependencies required

## 🚀 Installation

1. Download the latest release from the `exec/` directory
2. Extract the `copy-listener.exe` file to your desired location
3. Double-click the executable to start the listener

## 💻 Usage

### Basic Usage
1. Run `copy-listener.exe` by double-clicking the file
2. Select any text, file, or folder
3. Press `Ctrl+C` to copy
4. A success notification will appear confirming the copy operation

### Startup Integration
To run the listener automatically when Windows starts:
1. Press `Win + R` to open the Run dialog
2. Type `shell:startup` and press Enter
3. Copy `copy-listener.exe` to the startup folder
4. The listener will now start automatically with Windows

### Disabling the Listener
- **Keyboard Shortcut**: Press `Ctrl + Alt + Shift + C` to disable the listener
- **Visual Indicator**: The disable notification will appear when the listener is turned off

## 📸 Screenshots

### Successful Copy Notification
![Successful Copy](assets/success.png)

### Disabled State Notification
![Disabled State](assets/disable.png)

## 🔧 How It Works

Copy Listener monitors clipboard operations in the background and provides immediate visual feedback when content is successfully copied. The utility only activates when there's actual content selected, ensuring it doesn't interfere with normal system operations.

## 📁 Project Structure

```
c-v-listener/
├── assets/
│   ├── success.png      # Success notification image
│   └── disable.png      # Disable notification image
├── exec/
│   └── copy-listener.exe # Main executable
└── README.md            # This file
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## ⚠️ Disclaimer

This utility is provided as-is without any warranties. Use at your own risk.

---

**Note**: This utility is designed for Windows systems only. For other operating systems, please check for alternative solutions.
