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

#### Configuring Global Client Parameters

When initializing the `MediaWiki` client, you can provide global parameters that will be included in every API request by default. This is useful for setting a consistent `format`, debugging flags like `servedby`, or ensuring a specific `formatversion`.

These options are passed to the `MediaWiki` constructor:

```typescript
export interface MediaWikiOptions {
    /**
     * The base URL of the MediaWiki API (e.g., "https://en.wikipedia.org/w/api.php").
     * Required.
     */
    baseURL: string;
    /**
     * A string identifying the server responding to the request. (API parameter `servedby`)
     */
    servedby?: boolean | null;
    /**
     * Include the current timestamp in the response. (API parameter `curtimestamp`)
     */
    curtimestamp?: boolean | null;
    /**
     * Provide information about the response's language. (API parameter `responselanginfo`)
     */
    responselanginfo?: boolean | null;
    /**
     * Any request ID to be included in the response. (API parameter `requestid`)
     */
    requestid?: string | null;
    /**
     * The format of the output. Defaults to "json". (API parameter `format`)
     */
    format?: formatOutput | null; // Note: Currently, only "json" is supported by the SDK.
    /**
     * The version of the format to use. Defaults to 2. (API parameter `formatversion`)
     */
    formatversion?: formatVersion | null;
    /**
     * If set, replace non-ASCII characters with escape sequences. (API parameter `ascii`)
     */
    ascii?: boolean | null;
    /**
     * If set, encode response in UTF-8. (API parameter `utf8`)
     */
    utf8?: boolean | null;
}
```

**Example:**

```typescript
import { MediaWiki } from 'mediawiki-sdk';

// Initialize client with global debug parameters
const debugWiki = new MediaWiki({
  baseURL: 'https://en.wikipedia.org/w/api.php',
  servedby: true,      // Include server name in all responses
  curtimestamp: true,  // Include current timestamp in all responses
  requestid: 'my-app-debug-id-123' // Custom request ID
});

async function makeDebugQuery() {
  try {
    const response = await debugWiki.client.query({
      meta: ['siteinfo']
    });
    console.log('\n--- Global Parameters Example ---');
    console.log('Served by:', response.servedby);
    console.log('Current Timestamp:', response.curtimestamp);
    console.log('Request ID:', response.requestid);
    console.log('Format Version:', debugWiki.getParams().formatversion); // Accessing configured format version
  } catch (error) {
    console.error('Error with global parameters:', error);
  }
}
// makeDebugQuery(); // Uncomment to run example
```

#### Accessing Internal Client State (Debugging)

The `MediaWiki` client instance provides a few utility methods to inspect its internal state, which can be very helpful for debugging or understanding session management.

*   `wiki.isAuthorized(): boolean`: Checks if the client has successfully logged in and is currently authorized. (See [Authentication & Editing](#authentication--editing) for an example).
*   `wiki.getBaseURL(): string`: Returns the base URL configured for the API endpoint.
*   `wiki.getParams(): Record<string, any>`: Returns a copy of the default parameters that are included in every API request.
*   `wiki.getCookies(): Cookie[]`: Returns an array of `Cookie` objects currently stored in the internal cookie jar for the configured `baseURL`. This shows session cookies obtained during login.
*   `wiki.getDebugInfo(): object`: Returns a comprehensive object containing the `baseURL`, `params`, `authorized` status, and `cookies` for quick debugging overview.

**Example:**

```typescript
import { MediaWiki } from 'mediawiki-sdk';

const debugClient = new MediaWiki({
  baseURL: 'https://en.wikipedia.org/w/api.php'
});

console.log('\n--- Internal Client State (Debugging) ---');
console.log('Base URL:', debugClient.getBaseURL());
console.log('Default Params:', debugClient.getParams());
console.log('Is initially authorized:', debugClient.isAuthorized());

// Simulate login to see cookie changes
// await debugClient.login('YourBotUsername@YourBotPasswordName', 'your_bot_password_here'); // Uncomment after login
// console.log('Cookies after (simulated) login:', debugClient.getCookies());
// console.log('Full Debug Info:', debugClient.getDebugInfo());
```