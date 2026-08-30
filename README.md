# Dawn Shopify Theme

Welcome to the **Dawn** Shopify theme repository. Dawn is Shopify's reference theme, designed for performance, flexibility, and ease of use. It serves as the foundation for modern Online Store 2.0 Shopify themes.

## Features
- **Expressive Styling**: Customization options to match your brand without writing code.
- **Section Everywhere**: Add, reorder, and edit sections on all pages for complete layout control.
- **Optimized for Speed**: Built with modern CSS and minimal JavaScript to ensure lightning-fast page loads.

## Getting Started

To work on this theme locally, you will need the [Shopify CLI](https://shopify.dev/docs/themes/tools/cli).

### Prerequisites
- Node.js (version 18 or higher)
- Ruby (only required on certain environments, Shopify CLI handles most scenarios)

### Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/cashcartislatt/dawn-shopify-theme.git
   cd dawn-shopify-theme
   ```

2. **Log in to your Shopify store:**
   ```bash
   shopify login --store your-store-name.myshopify.com
   ```

3. **Start the local development server:**
   ```bash
   shopify theme dev
   ```
   This will sync the theme with your store and provide a local URL (e.g., `http://127.0.0.1:9292`) to preview your changes in real-time.

## Directory Structure
- `/assets`: Contains theme assets (images, CSS styles, JavaScript files).
- `/config`: Holds theme settings schemas and customized settings data.
- `/layout`: Theme layout files (the main wrapper templates).
- `/locales`: Translation files for localization.
- `/sections`: Individual page sections.
- `/snippets`: Reusable liquid code snippets.
- `/templates`: JSON/Liquid templates defining the page structures.
