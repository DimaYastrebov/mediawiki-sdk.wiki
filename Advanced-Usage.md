## 🚀 Advanced Usage

This section dives deeper into more complex topics and common patterns when working with `mediawiki-sdk`, helping you to leverage its full potential and handle common challenges.

### Handling API Continuations (Pagination)

The MediaWiki API often uses a "continuation" mechanism (represented by the `continue` property in responses) for queries that return a large number of results (e.g., searches, lists of pages, revisions). Instead of returning all results at once, the API sends a partial set and a `continue` token. To get the next set of results, you must include this `continue` token in your subsequent request.

The `mediawiki-sdk` returns the raw `continue` block in the `MediaWikiQueryResponse` (and other relevant response types) when continuation data is present. Currently, handling this requires manually chaining requests.

**Understanding the `continue` object:**

The `continue` property in a `MediaWikiQueryResponse` will typically contain an object with continuation tokens specific to the query modules you used. For example:
```json
{
  "batchcomplete": true,
  "continue": {
    "srcontinue": "123|abc", // Search continuation
    "continue": "||"         // General continuation
  },
  "query": {
    "searchinfo": { /* ... */ },
    "search": [ /* ... first batch of results ... */ ]
  }
}
```
You need to pass the values from this `continue` object back as parameters in your next `client.query()` call. The `continue` object might contain different keys depending on the `list`, `prop`, or `meta` modules used (e.g., `rvcontinue` for revisions, `apcontinue` for allpages, etc.).

**Example: Fetching all search results with pagination**

This example demonstrates how to loop through results, using the `continue` token until all data is fetched.

```typescript
import { MediaWiki, MediaWikiApiError } from 'mediawiki-sdk';

const wiki = new MediaWiki({
  baseURL: 'https://en.wikipedia.org/w/api.php'
});

async function fetchAllSearchResults(searchTerm: string, limitPerRequest: number = 50) {
  let allResults: any[] = [];
  let continueParams: Record<string, any> = {}; // Stores the continuation tokens

  console.log(`\n--- Fetching all search results for "${searchTerm}" ---`);

  while (true) {
    try {
      const response = await wiki.client.query({
        list: ['search'],
        srsearch: searchTerm,
        srlimit: limitPerRequest,
        ...continueParams // Spread the continue parameters into the request
      });

      if (response.query?.search) {
        allResults = allResults.concat(response.query.search);
        console.log(`Fetched ${response.query.search.length} results. Total so far: ${allResults.length}`);
      }

      // Check if there's a 'continue' object for the next batch
      if (response.continue) {
        continueParams = response.continue;
        // The general 'continue' token is also important, ensure it's propagated
        if (response.continue.continue !== undefined) {
          continueParams.continue = response.continue.continue;
        }
      } else {
        // No more 'continue' object, means all results have been fetched
        console.log('No more continuation token. All results fetched!');
        break; // Exit the loop
      }
    } catch (error) {
      if (error instanceof MediaWikiApiError) {
        console.error(`Error during pagination: ${error.info} (Code: ${error.code})`);
      } else {
        console.error('An unexpected error occurred during pagination:', error);
      }
      break; // Exit on error
    }
  }

  console.log(`\n--- All results for "${searchTerm}" (${allResults.length} total) ---`);
  // allResults.forEach(r => console.log(`- ${r.title}`)); // Uncomment to list all titles
  return allResults;
}

// Example usage: Fetch all pages containing "JavaScript"
// await fetchAllSearchResults('JavaScript', 20); // Fetch 20 results per request
```