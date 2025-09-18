# Nutrient Viewer with Custom Fonts - React + Vite

This project demonstrates how to implement custom font loading in Nutrient Viewer (formerly PSPDFKit) with React and Vite. The implementation includes support for 271+ custom fonts loaded dynamically from the public/fonts directory.

## Features

- ✅ Custom font loading for Nutrient Viewer content editor
- ✅ Support for both TTF and OTF font formats
- ✅ Dynamic font fetching with error handling
- ✅ 271+ fonts including system fonts, web fonts, and specialty fonts
- ✅ Optimized font loading with React refs to prevent re-creation

## Custom Font Implementation Guide

### Step 1: Font Directory Setup

1. Create a `fonts` directory in your `public` folder:
   ```
   public/
   └── fonts/
       ├── YourFont-Regular.ttf
       ├── YourFont-Bold.ttf
       ├── AnotherFont.otf
       └── ...
   ```

2. Place all your custom fonts (.ttf and .otf files) in the `public/fonts/` directory.

### Step 2: Font List Configuration

1. Open `src/components/pdf-viewer-component.jsx`

2. Update the `fontFiles` array with your font filenames:
   ```javascript
   const fontFiles = [
     "YourFont-Regular.ttf",
     "YourFont-Bold.ttf",
     "AnotherFont.otf",
     // Add all your font files here
   ];
   ```

### Step 3: Font Fetcher Implementation

The component includes a `fetcher` function that handles font loading:

```javascript
const fetcher = (fontFileName) =>
  fetch(`${window.location.origin}/${fontFileName}`).then((r) => {
    if (r.status === 200) {
      return r.blob();
    } else {
      throw new Error(`Failed to load font: ${fontFileName}`);
    }
  });
```

### Step 4: Nutrient Viewer Configuration

Fonts are registered with Nutrient Viewer using the Font constructor:

```javascript
const customFonts = fontFiles.map(
  (font) =>
    new NutrientViewer.Font({
      name: `fonts/${font}`,
      callback: fetcher,
    }),
);
```

### Step 5: Loading Fonts in Viewer

Pass the custom fonts to the Nutrient Viewer configuration:

```javascript
NutrientViewer.load({
  licenseKey: import.meta.env.VITE_lkey,
  container,
  document: props.document,
  customFonts: customFonts, // Include your custom fonts here
  toolbarItems: [
    ...NutrientViewer.defaultToolbarItems,
    { type: "content-editor" },
  ],
});
```

## Automatic Font Discovery (Advanced)

For projects with frequently changing fonts, you can implement automatic font discovery:

```javascript
// Alternative approach: Dynamically load font list
const loadFontList = async () => {
  try {
    const response = await fetch('/api/fonts'); // Your API endpoint
    const fontList = await response.json();
    return fontList;
  } catch (error) {
    console.error('Failed to load font list:', error);
    return []; // Fallback to empty array
  }
};
```

## Font Format Support

| Format | Extension | Support |
|--------|-----------|---------|
| TrueType | `.ttf` | ✅ Fully Supported |
| OpenType | `.otf` | ✅ Fully Supported |
| WOFF | `.woff` | ⚠️ Check browser compatibility |
| WOFF2 | `.woff2` | ⚠️ Check browser compatibility |

## Performance Considerations

1. **Lazy Loading**: Fonts are loaded only when requested by the content editor
2. **Caching**: Browser caches font files for subsequent uses
3. **Error Handling**: Failed font loads don't break the application
4. **Memory Management**: Uses React refs to prevent unnecessary font object recreation

## Troubleshooting

### Fonts Not Appearing in Content Editor

1. **Check file paths**: Ensure fonts are in `public/fonts/` directory
2. **Verify font names**: Font filenames in code must match actual files
3. **Browser Network Tab**: Check if font requests are returning 200 status
4. **Console Errors**: Look for font loading error messages

### Common Issues

| Issue | Solution |
|-------|----------|
| 404 Font Not Found | Verify file path and filename spelling |
| Font loads but doesn't appear | Check if font file is corrupted |
| Performance issues | Reduce number of fonts or implement lazy loading |

## Font Licensing Notice

⚠️ **IMPORTANT LICENSING INFORMATION** ⚠️

**Font licenses must be managed and organized by the implementing organization.**

### Licensing Requirements

- **Commercial Fonts**: Ensure you have proper commercial licenses for fonts used in production
- **System Fonts**: Verify redistribution rights for system fonts included in your bundle
- **Open Source Fonts**: Comply with respective open source licenses (SIL OFL, Apache, etc.)
- **Web Font Services**: Follow terms of service for fonts from Google Fonts, Adobe Fonts, etc.

### Legal Considerations

1. **Redistribution Rights**: Not all fonts can be redistributed with your application
2. **Usage Scope**: Some licenses limit usage to specific domains or applications
3. **Attribution**: Some fonts require attribution in your application
4. **Embedding Permissions**: Verify that fonts allow embedding in web applications

### Recommended Actions

1. **Audit Font Sources**: Document the source and license of each font
2. **Legal Review**: Have legal counsel review font licensing for commercial projects
3. **Font Management**: Implement a font management system to track licenses
4. **Remove Unlicensed Fonts**: Remove any fonts without proper licensing from production

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Nutrient Viewer license key

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file with your license key:
   ```
   VITE_lkey=your_nutrient_viewer_license_key
   ```

4. Place your custom fonts in `public/fonts/`

5. Update the font list in `src/components/pdf-viewer-component.jsx`

6. Start the development server:
   ```bash
   npm run dev
   ```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Tech Stack

- **React** - UI library
- **Vite** - Build tool and dev server
- **Nutrient Viewer** - PDF viewing and editing
- **Custom Font Loading** - Dynamic font integration

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test font loading functionality
5. Submit a pull request

## License

This project template is open source. However, individual fonts may have their own licensing terms that must be respected.
