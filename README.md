# My Custom Theme

A beautiful custom theme for Visual Studio Code.

## Installation

1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "My Custom Theme"
4. Click Install
5. Click Set Color Theme and select "My Custom Theme"

## Development

### Prerequisites
- Node.js and npm
- VS Code

### Setup
```bash
npm install -g vsce
```

### Build
```bash
vsce package
```

This will create a `.vsix` file that you can install locally or publish to the VS Code Marketplace.

### Publish
```bash
vsce publish
```

## Customization

Edit `themes/my-custom-theme-color-theme.json` to customize colors.

## License

MIT
