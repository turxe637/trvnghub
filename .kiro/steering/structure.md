# Project Structure

## Root Directory

```
.
├── index.html          # Main UN homepage (single-page static snapshot)
├── _extra/             # Additional resources or archived content
├── .kiro/              # Kiro AI assistant configuration
│   └── steering/       # AI guidance documents
└── .vscode/            # VSCode editor settings
```

## File Organization

### Main Content

- **index.html**: Complete UN homepage with embedded styles and scripts
  - Self-contained HTML document (~3600+ lines)
  - Inline `<style>` blocks for custom CSS
  - Inline `<script>` blocks for configuration and custom JavaScript
  - External resource references via CDN links

### Supporting Directories

- **\_extra/**: Reserved for supplementary files or archived materials
- **.kiro/**: AI assistant workspace configuration
- **.vscode/**: Editor-specific settings

## HTML Structure Patterns

### Document Organization

1. **Head Section**: Meta tags, external CSS/JS references, inline styles
2. **Body Section**:
   - Skip navigation link
   - Google Tag Manager (noscript)
   - Header with navbar
   - Main content regions
   - Footer
   - Inline scripts for initialization

### Content Regions

- **Header/Navbar**: UN branding, navigation menu, language switcher
- **Hero Section**: Featured content carousel
- **Content Sections**: News, events, fact cards, multimedia
- **Footer**: Links, social media, copyright

### CSS Architecture

- External stylesheets loaded from UN servers and CDNs
- Inline `<style>` blocks for page-specific overrides
- Bootstrap 3 grid system (`.container`, `.row`, `.col-*`)
- Custom UN theme classes (`.front-wrapper`, `.unorg-home-hero`, etc.)

### JavaScript Patterns

- jQuery-based DOM manipulation
- Drupal.settings configuration object
- Bootstrap component initialization
- Owl Carousel for content sliders

## Naming Conventions

### CSS Classes

- **Bootstrap classes**: Standard Bootstrap 3 naming (`.btn`, `.navbar`, `.container`)
- **Drupal classes**: Drupal 7 conventions (`.block`, `.region`, `.view-*`, `.node-type-*`)
- **Custom classes**: UN-specific (`.unorg-home-hero`, `.blockquote-promo`, `.call-to-action`)

### Language/Locale Classes

- Body classes indicate language: `.i18n-en`, `.i18n-es`, `.i18n-ar`, etc.
- RTL support via `.i18n-ar` specific styles

### State Classes

- `.front` - Homepage
- `.not-logged-in` - Anonymous user
- `.not-front` - Internal pages (not applicable to this static file)

## External Dependencies

All external resources are referenced via absolute URLs:

- **UN Servers**: `https://www.un.org/sites/un2.un.org/...`
- **CDNs**: `https://cdn.jsdelivr.net/...`
- **Google Fonts**: `https://fonts.googleapis.com/...`

No local asset files are included in this repository.
