## 📦 Installation

`mediawiki-sdk` is available as an [npm package](https://www.npmjs.com/package/mediawiki-sdk) for Node.js environments and modern browsers, and also via CDN for direct browser usage.

### Node.js & Bundlers (npm/Yarn)

To install the package in your Node.js project or a frontend project using a bundler (like Webpack, Rollup, Vite), use npm or Yarn:

```bash
# Using npm
npm install mediawiki-sdk

# Using Yarn
yarn add mediawiki-sdk
```

Once installed, you can import the `MediaWiki` class into your JavaScript/TypeScript files:

```typescript
// For TypeScript or ESM in Node.js / Bundlers
import { MediaWiki } from 'mediawiki-sdk';

// For CommonJS in Node.js (if you're not using TypeScript or ESM features)
// const { MediaWiki } = require('mediawiki-sdk');

const wiki = new MediaWiki({
  baseURL: 'https://en.wikipedia.org/w/api.php' // Or your desired wiki API endpoint
});

// Now you can start interacting with the API
// wiki.client.page(['Main Page']).then(page => console.log(page.title()));
```

### Browser (CDN)

For direct use in a web browser without a bundler, you can include `mediawiki-sdk` via a CDN (Content Delivery Network). We recommend using [jsDelivr](https://www.jsdelivr.com/package/npm/mediawiki-sdk) for reliable and fast delivery.

Include the following `<script>` tag in your HTML file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MediaWiki SDK Example</title>
</head>
<body>
    <h1>Browser Example</h1>

    <!-- Include the SDK using type="module" for ES Module support -->
    <script type="module">
        import { MediaWiki } from 'https://cdn.jsdelivr.net/npm/mediawiki-sdk/dist/esm/index.min.js';

        // Now you can use the MediaWiki class directly in your script
        const wiki = new MediaWiki({
            baseURL: 'https://en.wikipedia.org/w/api.php'
        });

        // Example: Fetching a page title and logging it to the console
        wiki.client.page(['Wikipedia']).then(page => {
            console.log('Page Title:', page.title());
        }).catch(error => {
            console.error('Error fetching page:', error);
        });
    </script>
</body>
</html>