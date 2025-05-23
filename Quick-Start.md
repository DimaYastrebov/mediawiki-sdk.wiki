## 🚀 Quick Start

This guide will get you up and running with `mediawiki-sdk` in no time. We'll cover the basics of initializing the client and making your first API calls to fetch page information.

### 1. Initialize the `MediaWiki` Client

First, you need to import the `MediaWiki` class and create an instance of it. The most important option is `baseURL`, which points to your wiki's API endpoint. For example, for English Wikipedia, it's `https://en.wikipedia.org/w/api.php`.

```typescript
import { MediaWiki } from 'mediawiki-sdk';

const wiki = new MediaWiki({
  baseURL: 'https://en.wikipedia.org/w/api.php', // Use your wiki's API endpoint
  // Optional: add more global API parameters here if needed
  // formatversion: 2, // Default is 2 for modern responses
  // servedby: true,    // Include server name in response for debugging
});

console.log('MediaWiki client initialized!');
```

**Note:** `baseURL` can end with `/w/api.php` or just `/w`. The SDK will automatically append `/api.php` if it's missing.

### 2. Fetch Basic Page Information

The most common operation is to retrieve data about a specific page. You can use the `client.page()` method, which fetches common properties like content, categories, and revisions.

```typescript
// Fetch data for the 'Albert Einstein' page
wiki.client.page(['Albert Einstein'])
  .then(page => {
    if (page.batchcomplete && page.query && page.query.pages) {
      // client.page() returns a wrapper class for convenience
      console.log('Page Title:', page.title()); // Get the page title
      console.log('HTML Extract:', page.html().substring(0, 200) + '...'); // Get a snippet of HTML content

      // Example of accessing raw data if needed
      const pageId = Object.keys(page.query.pages)[0];
      const rawPageData = page.query.pages[pageId];
      console.log('Raw Page ID:', rawPageData.pageid);
      console.log('Categories:', rawPageData.categories?.map(cat => cat.title));
    } else {
      console.log('Page not found or empty response.');
    }
  })
  .catch(error => {
    console.error('Error fetching page:', error);
  });
```

### 3. Get a Page Summary (Extract)

If you only need a brief introduction or snippet of a page, the `client.summary()` method is perfect. It returns the lead section of the page in plain text.

```typescript
// Get a summary for 'Artificial Intelligence'
wiki.client.summary({ title: 'Artificial Intelligence' })
  .then(summary => {
    // client.summary() also returns a wrapper class
    console.log('\nAI Summary:');
    console.log(summary.text().substring(0, 300) + '...');
  })
  .catch(error => {
    console.error('Error fetching summary:', error);
  });
```

### 4. Search for Pages

Looking for something specific? The `client.search()` method allows you to perform full-text searches on the wiki.

```typescript
// Search for pages related to 'quantum physics'
wiki.client.search('quantum physics')
  .then(response => {
    console.log('\nSearch Results for "quantum physics":');
    if (response.query && response.query.search.length > 0) {
      response.query.search.forEach(result => {
        console.log(`- ${result.title} (ID: ${result.pageid})`);
        console.log(`  Snippet: ${result.snippet?.replace(/<[^>]*>/g, '')}...`); // Remove HTML tags from snippet
      });
    } else {
      console.log('No search results found.');
    }
  })
  .catch(error => {
    console.error('Error during search:', error);
  });
```

### Next Steps

You've learned the basics! For more detailed examples and information on all available methods and advanced features (like authentication, editing, and custom queries), check out the **[API Reference](https://github.com/DimaYastrebov/mediawiki-sdk/wiki/API-Reference)** and **[Advanced Usage](https://github.com/DimaYastrebov/mediawiki-sdk/wiki/Advanced-Usage)** sections.