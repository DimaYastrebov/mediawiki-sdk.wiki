## 📚 API Reference

This section provides a detailed breakdown of all available methods in the `mediawiki-sdk` client, their parameters, return types, and practical usage examples. All methods are asynchronous and return Promises, so remember to use `async/await` or `.then().catch()`.

Before diving in, ensure you have initialized your `MediaWiki` client instance as shown in the [Quick Start](https://github.com/DimaYastrebov/mediawiki-sdk/wiki/Quick-Start) guide:

```typescript
import { MediaWiki } from 'mediawiki-sdk';

const wiki = new MediaWiki({
  baseURL: 'https://en.wikipedia.org/w/api.php'
});
```

### Error Handling

All API calls can throw a `MediaWikiApiError` if the request fails (e.g., network issues, invalid parameters, authentication errors, or API-specific errors). It's crucial to wrap your API calls in `try...catch` blocks to handle these gracefully.

The `MediaWikiApiError` class provides extra details:

*   `status`: The HTTP status code (e.g., `400`, `403`, `500`).
*   `code`: (Optional) The specific MediaWiki API error code (e.g., `'badtoken'`, `'permissiondenied'`).
*   `info`: (Optional) A human-readable description from the API about the error.
*   `responseText`: The raw response text from the API.
*   `responseData`: The parsed JSON response, which might contain the `error` object.

```typescript
try {
  const page = await wiki.client.page(['NonExistentPage123']);
  // Handle successful response
} catch (error) {
  if (error instanceof MediaWikiApiError) {
    console.error(`API Error: ${error.message}`);
    console.error(`HTTP Status: ${error.status}`);
    console.error(`MediaWiki Code: ${error.code}`);
    console.error(`MediaWiki Info: ${error.info}`);
  } else {
    console.error('An unexpected error occurred:', error);
  }
}
```

---

### Core Query Method

The `client.query()` method is the most flexible and powerful way to interact with the MediaWiki API. It directly maps to the `action=query` API module and allows you to combine various data types (`prop`, `list`, `meta`) in a single request. Many other `client` methods are convenience wrappers around `client.query()`.

#### `client.query(options: MediaWikiPageOptions): Promise<MediaWikiQueryResponse>`

Performs a generic `action=query` API request. This method offers fine-grained control over what data to retrieve.

*   **`options`** (`MediaWikiPageOptions`): An object specifying the query parameters. This interface encompasses a wide range of options for `prop`, `list`, and `meta` modules, as well as page identification (e.g., `title`, `titles`, `pageids`), search parameters (`srsearch`), and more.
    *   **Refer to the `MediaWikiPageOptions` interface in the source code for a full list of available properties and their descriptions.**
    *   **Commonly used `options` properties:**
        *   `titles?: string[]`: An array of page titles to query.
        *   `pageids?: string[]`: An array of page IDs to query.
        *   `prop?: MediaWikiPageOptionsProp[]`: Which properties to get for queried pages (e.g., `"extracts"`, `"revisions"`, `"categories"`).
        *   `list?: MediaWikiPageOptionsList[]`: Which lists of pages/data to get (e.g., `"allpages"`, `"random"`, `"search"`).
        *   `meta?: MediaWikiPageOptionsMeta[]`: Which meta information about the wiki or user to get (e.g., `"siteinfo"`, `"userinfo"`, `"tokens"`).
        *   `srsearch?: string`: Search term for `list=search` queries.
        *   `indexpageids?: boolean`: Include page ID at the top level for easier parsing when using `titles` or `pageids`.

*   **Returns**: `Promise<MediaWikiQueryResponse>`: A promise that resolves to the raw MediaWiki API response object. The structure of this object varies greatly depending on the `prop`, `list`, and `meta` parameters used. It includes `query` object with requested data, and potentially `continue` for pagination, `warnings`, or `errors`.

**Examples:**

```typescript
// Example 1: Get page extract and categories for multiple pages
try {
  const response = await wiki.client.query({
    titles: ['Node.js', 'TypeScript'],
    prop: ['extracts', 'categories'],
    exintro: true, // Only lead section for extract
    explaintext: true, // Plain text for extract
    indexpageids: true // Get page IDs at top level of query.pages
  });

  if (response.query && response.query.pages) {
    console.log('\n--- Query Example 1: Page Extracts & Categories ---');
    response.query.pageids?.forEach(pageId => {
      const page = response.query.pages[pageId];
      console.log(`Title: ${page.title}`);
      console.log(`Extract: ${page.extract?.substring(0, 150)}...`);
      console.log(`Categories: ${page.categories?.map(c => c.title).join(', ')}`);
      console.log('---');
    });
  }
} catch (error) {
  console.error('Error in Query Example 1:', error);
}

// Example 2: Get user information and all site messages
try {
  const response = await wiki.client.query({
    meta: ['userinfo', 'allmessages'],
    uiprop: '*' // Get all user preferences
  });

  if (response.query) {
    console.log('\n--- Query Example 2: User Info & Site Messages ---');
    console.log('Logged in as:', response.query.userinfo?.name);
    console.log('Site Messages (first 5):', response.query.allmessages?.slice(0, 5).map((m: any) => m.name));
    console.log('---');
  }
} catch (error) {
  console.error('Error in Query Example 2:', error);
}

// Example 3: Perform a search and get searchinfo
try {
  const response = await wiki.client.query({
    list: ['search'],
    srsearch: 'JavaScript framework',
    srlimit: 3,
    srprop: ['size', 'wordcount', 'timestamp'] // Additional properties for search results
  });

  if (response.query && response.query.search) {
    console.log('\n--- Query Example 3: Search Results ---');
    console.log('Total hits:', response.query.searchinfo?.totalhits);
    response.query.search.forEach(result => {
      console.log(`Title: ${result.title}, Size: ${result.size} bytes, Words: ${result.wordcount}`);
    });
    console.log('---');
  }
} catch (error) {
  console.error('Error in Query Example 3:', error);
}
```

### Page Information & Content

These methods provide convenient ways to retrieve various details about wiki pages, from their raw content to summaries, categories, and revision history.

#### `client.page(titles: string[]): Promise<MediaWikiQueryPageResponseClass>`

Fetches comprehensive data for one or more pages by their titles. This method is a high-level wrapper around `client.query` specifically configured to retrieve basic info, extracts (HTML content), categories, and revisions.

*   **`titles`** (`string[]`): An array of page titles (e.g., `['Main Page', 'Wikipedia']`). This parameter is mandatory and must not be empty.
*   **Returns**: `Promise<MediaWikiQueryPageResponseClass>`: A promise that resolves to an instance of `MediaWikiQueryPageResponseClass`. This class provides handy methods to access page data:
    *   `title(): string`: Returns the title of the first page found.
    *   `html(): string`: Returns the HTML extract of the first page found (if `extracts` property was requested).
    *   `categories(): string[]`: Returns an array of category titles for the first page.
    *   `edit(options: MediaWikiQueryEditPageOptions): Promise<MediaWikiQueryEditPageResponseClass>`: Allows editing the page directly from the `page` object (requires login and a valid token).
    *   You can also access the raw `query` object via `response.query` for full details, including `pages` object keyed by page ID.

**Example:**

```typescript
// Fetch data for a single page and access its properties
try {
  const pageResponse = await wiki.client.page(['TypeScript']);

  if (pageResponse.batchcomplete && pageResponse.query?.pages) {
    console.log('\n--- Page Information Example ---');
    console.log('Page Title:', pageResponse.title());
    console.log('Categories:', pageResponse.categories().join(', '));
    console.log('HTML Extract (first 100 chars):', pageResponse.html().substring(0, 100) + '...');

    // Access raw data if needed (e.g., for multiple pages or specific details)
    const pageId = Object.keys(pageResponse.query.pages)[0];
    const rawPage = pageResponse.query.pages[pageId];
    console.log('Last Revision ID:', rawPage.lastrevid);
  } else {
    console.log('Page "TypeScript" not found or empty response.');
  }
} catch (error) {
  console.error('Error fetching page information:', error);
}
```

#### `client.summary(options: MediaWikiQuerySummaryOptions): Promise<MediaWikiQuerySummaryResponseClass>`

Retrieves a concise plain-text summary (extract) of a specific page. This is useful for displaying brief descriptions without the full page content or HTML formatting.

*   **`options`** (`MediaWikiQuerySummaryOptions`): An object containing:
    *   `title` (`string`): The title of the page to get a summary for. This is mandatory and must be a non-empty string.
*   **Returns**: `Promise<MediaWikiQuerySummaryResponseClass>`: A promise that resolves to an instance of `MediaWikiQuerySummaryResponseClass`. This class provides a convenient `text()` method:
    *   `text(): string`: Returns the plain-text summary of the page.

**Example:**

```typescript
// Get a plain-text summary for 'Artificial Intelligence'
try {
  const summaryResponse = await wiki.client.summary({ title: 'Artificial Intelligence' });

  if (summaryResponse.batchcomplete && summaryResponse.query?.pages) {
    console.log('\n--- Page Summary Example ---');
    console.log('AI Summary (first 200 chars):\n', summaryResponse.text().substring(0, 200) + '...');
  } else {
    console.log('Summary for "Artificial Intelligence" not found or empty response.');
  }
} catch (error) {
  console.error('Error fetching summary:', error);
}
```

#### `client.categories(options: MediaWikiQueryCategoriesOptions): Promise<MediaWikiQueryCategoriesResponse>`

Retrieves a list of categories that a specific wiki page belongs to.

*   **`options`** (`MediaWikiQueryCategoriesOptions`): An object containing:
    *   `title` (`string`): The title of the page to get categories for. This is mandatory and must be a non-empty string.
*   **Returns**: `Promise<MediaWikiQueryCategoriesResponse>`: A promise that resolves to the raw API response containing the categories. The categories are found in `response.query.pages[pageId].categories`.

**Example:**

```typescript
// Get categories for 'JavaScript'
try {
  const categoriesResponse = await wiki.client.categories({ title: 'JavaScript' });

  if (categoriesResponse.batchcomplete && categoriesResponse.query?.pages) {
    console.log('\n--- Page Categories Example ---');
    const pageId = Object.keys(categoriesResponse.query.pages)[0];
    const categories = categoriesResponse.query.pages[pageId]?.categories;

    if (categories && categories.length > 0) {
      console.log(`Categories for 'JavaScript': ${categories.map(c => c.title).join(', ')}`);
    } else {
      console.log('No categories found for "JavaScript".');
    }
  }
} catch (error) {
  console.error('Error fetching categories:', error);
}
```

#### `client.revisions(options: MediaWikiQueryRevisionsOptions): Promise<MediaWikiQueryRevisionsResponse>`

Retrieves the revision history for a specified page. You can limit the number of revisions returned.

*   **`options`** (`MediaWikiQueryRevisionsOptions`): An object containing:
    *   `title` (`string`): The title of the page to get revisions for. This is mandatory and must be a non-empty string.
    *   `rvlimit?` (`number`): Optional. The maximum number of revisions to retrieve. Defaults to API's standard limit (often 10 for users).
*   **Returns**: `Promise<MediaWikiQueryRevisionsResponse>`: A promise that resolves to the raw API response containing the revisions. The revisions are found in `response.query.pages[pageId].revisions`. Each revision includes details like `revid`, `user`, `timestamp`, `comment`, etc.

**Example:**

```typescript
// Get the last 3 revisions for 'MediaWiki'
try {
  const revisionsResponse = await wiki.client.revisions({ title: 'MediaWiki', rvlimit: 3 });

  if (revisionsResponse.batchcomplete && revisionsResponse.query?.pages) {
    console.log('\n--- Page Revisions Example ---');
    const pageId = Object.keys(revisionsResponse.query.pages)[0];
    const revisions = revisionsResponse.query.pages[pageId]?.revisions;

    if (revisions && revisions.length > 0) {
      console.log(`Last ${revisions.length} revisions for 'MediaWiki':`);
      revisions.forEach(rev => {
        console.log(`- Rev ID: ${rev.revid}, User: ${rev.user}, Timestamp: ${rev.timestamp}, Comment: "${rev.comment}"`);
      });
    } else {
      console.log('No revisions found for "MediaWiki" or page does not exist.');
    }
  }
} catch (error) {
  console.error('Error fetching revisions:', error);
}
```

#### `client.parse(options: MediaWikiQueryParseOptions): Promise<MediaWikiQueryParseResponseClass>`

Parses raw wikitext or an existing page's content, returning rendered HTML, categories, links, and other structured data. This is useful for displaying wiki content in an application.

*   **`options`** (`MediaWikiQueryParseOptions`): An object defining the parsing task. You must provide one of:
    *   `page?` (`string`): The title of an existing page to parse.
    *   `pageid?` (`number`): The ID of an existing page to parse.
    *   `text?` (`string`): Raw wikitext string to parse. If using `text`, `title` (context title) is often required.
    *   **Common optional parameters:**
        *   `title?` (`string`): Context title for parsing `text`.
        *   `redirects?` (`boolean`): Whether to resolve redirects for `page` or `pageid`.
        *   `wrapoutputclass?` (`string`): Custom CSS class for the output HTML.
*   **Returns**: `Promise<MediaWikiQueryParseResponseClass>`: A promise that resolves to an instance of `MediaWikiQueryParseResponseClass`. This class provides convenient methods:
    *   `text(): string`: Returns the parsed HTML content.
    *   `html(): string`: Alias for `text()`, returns the parsed HTML content.
    *   `title(): string`: Returns the title of the parsed page.
    *   `categories(): string[]`: Returns an array of category titles found during parsing.

**Examples:**

```typescript
// Example 1: Parse wikitext string
try {
  const parseResponse = await wiki.client.parse({
    text: "Hello '''world'''! This is a [[test link]].",
    title: "Example Page" // Context title is good practice for parsing arbitrary text
  });

  if (parseResponse.parse) {
    console.log('\n--- Wikitext Parse Example ---');
    console.log('Parsed HTML:', parseResponse.html());
    console.log('Links:', parseResponse.parse.links?.map((l: any) => l.title));
  }
} catch (error) {
  console.error('Error parsing wikitext:', error);
}

// Example 2: Parse an existing page
try {
  const parseExistingPageResponse = await wiki.client.parse({
    page: 'Special:RandomPage' // Parse a random page
  });

  if (parseExistingPageResponse.parse) {
    console.log('\n--- Existing Page Parse Example ---');
    console.log('Parsed Page Title:', parseExistingPageResponse.title());
    console.log('Parsed HTML (first 100 chars):', parseExistingPageResponse.html().substring(0, 100) + '...');
    console.log('Categories:', parseExistingPageResponse.categories());
  }
} catch (error) {
  console.error('Error parsing existing page:', error);
}
```

### Search & Autocomplete

These methods allow you to search for pages on the wiki, either through full-text search or for autocomplete-like suggestions.

#### `client.search(srsearch: string, srnamespace?: string[] | null, srlimit?: number | null): Promise<MediaWikiQuerySearchResponse>`

Performs a full-text search across the wiki using the `action=query&list=search` API module. This is ideal for finding pages based on keywords in their titles or content.

*   **`srsearch`** (`string`): The search query string. This is mandatory and must be a non-empty string.
*   **`srnamespace?`** (`string[] | null`): Optional. An array of namespace IDs (as strings, e.g., `['0', '1', '14']` for main, talk, and category namespaces) to limit the search to. If `null` or omitted, searches all default searchable namespaces.
*   **`srlimit?`** (`number | null`): Optional. The maximum number of search results to return. Defaults to `10`.
*   **Returns**: `Promise<MediaWikiQuerySearchResponse>`: A promise that resolves to the API response object. The search results are found in `response.query.search`, and metadata (like total hits) in `response.query.searchinfo`.

**Example:**

```typescript
// Perform a full-text search for 'JavaScript framework'
try {
  const searchResponse = await wiki.client.search('JavaScript framework', ['0']); // Search only in main namespace

  if (searchResponse.batchcomplete && searchResponse.query) {
    console.log('\n--- Full-Text Search Example ---');
    console.log(`Total search results for "JavaScript framework": ${searchResponse.query.searchinfo?.totalhits}`);
    
    if (searchResponse.query.search.length > 0) {
      console.log('Top 5 results:');
      searchResponse.query.search.slice(0, 5).forEach(result => {
        console.log(`- ${result.title} (Page ID: ${result.pageid})`);
        console.log(`  Snippet: ${result.snippet?.replace(/<[^>]*>/g, '')}...`); // Clean HTML from snippet
      });
    } else {
      console.log('No results found.');
    }
  }
} catch (error) {
  console.error('Error during full-text search:', error);
}
```

#### `client.opensearch(options: MediaWikiQueryOpenSearchOptions): Promise<MediaWikiQueryOpenSearchResponse>`

Performs an OpenSearch query, typically used for autocomplete suggestions. It returns a simplified array of `[query, titles, descriptions, urls]`.

*   **`options`** (`MediaWikiQueryOpenSearchOptions`): An object containing:
    *   **`search`** (`string`): The search string for suggestions. Mandatory.
    *   `namespace?` (`number[]`): Optional. An array of numeric namespace IDs to limit the search.
    *   `limit?` (`number`): Optional. The maximum number of suggestions to return. Defaults to `10`.
*   **Returns**: `Promise<MediaWikiQueryOpenSearchResponse>`: A promise that resolves to an array following the OpenSearch specification: `[query: string, results: string[], descriptions: string[], urls: string[]]`.

**Example:**

```typescript
// Get autocomplete suggestions for 'artifici'
try {
  const opensearchResponse = await wiki.client.opensearch({
    search: 'artifici',
    limit: 5
  });

  console.log('\n--- OpenSearch (Autocomplete) Example ---');
  const [query, titles, descriptions, urls] = opensearchResponse;

  console.log(`Query: "${query}"`);
  if (titles.length > 0) {
    titles.forEach((title, index) => {
      console.log(`- ${title}`);
      if (descriptions[index]) {
        console.log(`  Description: ${descriptions[index]}`);
      }
      console.log(`  URL: ${urls[index]}`);
    });
  } else {
    console.log('No suggestions found.');
  }
} catch (error) {
  console.error('Error during OpenSearch:', error);
}
```

### Site & User Information

These methods allow you to retrieve general information about the wiki site itself, as well as details about the current user (whether logged in or anonymous).

#### `client.siteInfo(): Promise<MediaWikiQuerySiteInfoResponse>`

Fetches extensive general information about the MediaWiki site, such as the main page title, site name, software version, available namespaces, image limits, and various configurations. This information is loaded internally by the `MediaWiki` client after the first call and can be accessed via `wiki.getSiteName()`, `wiki.getNamespaceList()`, etc.

*   **Returns**: `Promise<MediaWikiQuerySiteInfoResponse>`: A promise that resolves to the raw API response object containing site general info (`response.query.general`), namespaces (`response.query.namespaces`), and other details.

**Example:**

```typescript
// Fetch site information
try {
  const siteInfoResponse = await wiki.client.siteInfo();

  if (siteInfoResponse.batchcomplete && siteInfoResponse.query?.general) {
    console.log('\n--- Site Information Example ---');
    console.log('Site Name:', siteInfoResponse.query.general.sitename);
    console.log('Main Page:', siteInfoResponse.query.general.mainpage);
    console.log('MediaWiki Version:', siteInfoResponse.query.general.generator);
    console.log('Default Language:', siteInfoResponse.query.general.lang);

    // Accessing namespaces using the helper method
    console.log('Namespaces (first 5):');
    wiki.getNamespaceArray().slice(0, 5).forEach(ns => {
      console.log(`- ID: ${ns.id}, Name: ${ns.name || '(Main)'}`);
    });
  }
} catch (error) {
  console.error('Error fetching site info:', error);
}
```

#### `client.userInfo(): Promise<MediaWikiQueryUserInfoResponseClass>`

Retrieves comprehensive details about the current user making the API request. This includes their user ID, username, group memberships, rights, preferences, edit count, and more.

*   **Returns**: `Promise<MediaWikiQueryUserInfoResponseClass>`: A promise that resolves to an instance of `MediaWikiQueryUserInfoResponseClass`. This class provides convenient methods to access user data:
    *   `isAnonymous(): boolean`: Checks if the user is anonymous (not logged in).
    *   `getUserId(): number`: Returns the user's ID.
    *   `getUserName(): string`: Returns the user's username (or IP for anonymous users).
    *   `getUserInfo(): MediaWikiQueryUserInfoDetails`: Returns the raw user information object.
    *   `getUserOptions(): MediaWikiQueryUserInfoOptions`: Returns an object with user preferences.

**Example:**

```typescript
// Get information about the current user
try {
  const userInfoResponse = await wiki.client.userInfo();

  console.log('\n--- User Information Example ---');
  console.log('Is Anonymous:', userInfoResponse.isAnonymous());
  console.log('User ID:', userInfoResponse.getUserId());
  console.log('Username:', userInfoResponse.getUserName());

  if (!userInfoResponse.isAnonymous()) {
    const userInfo = userInfoResponse.getUserInfo();
    console.log('Groups:', userInfo.groups.join(', '));
    console.log('Edit Count:', userInfo.editcount);
    console.log('Preferred Language:', userInfo.options.language);
  } else {
    console.log('Logged out. Login to see more user details.');
  }
} catch (error) {
  console.error('Error fetching user info:', error);
}
```

#### `wiki.isLoggedIn(): Promise<boolean>`

A convenience method directly on the `MediaWiki` client instance (not `client.*`) that checks if the current session is authenticated (i.e., if a user is logged in). It internally calls `client.userInfo()` to determine the status.

*   **Returns**: `Promise<boolean>`: A promise that resolves to `true` if a user is logged in, `false` otherwise.

**Example:**

```typescript
// Check if the current session is logged in
try {
  const loggedIn = await wiki.isLoggedIn();
  console.log('\n--- Is Logged In Example ---');
  console.log('Currently logged in:', loggedIn);
} catch (error) {
  console.error('Error checking login status:', error);
}
```

#### `client.getToken(options: MediaWikiQueryTokensOptions): Promise<MediaWikiQueryTokensResponseClass>`

Retrieves various security tokens required for performing write actions (like editing, watching, logging in). The CSRF token (also known as `edittoken`) is the most commonly used for modifications.

*   **`options`** (`MediaWikiQueryTokensOptions`): An object containing:
    *   `type` (`string[]`): An array of strings specifying the types of tokens to retrieve (e.g., `['csrf']`, `['login', 'watch']`).
*   **Returns**: `Promise<MediaWikiQueryTokensResponseClass>`: A promise that resolves to an instance of `MediaWikiQueryTokensResponseClass`. This class provides convenient methods to access specific tokens:
    *   `getCsrfToken(): string`: Returns the CSRF token.
    *   `getWatchToken(): string`: Returns the watch token.
    *   `getPatrolToken(): string`: Returns the patrol token.
    *   `getRollbackToken(): string`: Returns the rollback token.
    *   `getUserRightsToken(): string`: Returns the user rights token.
    *   `getLoginToken(): string`: Returns the login token.
    *   `getCreateAccountToken(): string`: Returns the create account token.
    *   `getEditToken(): string`: Alias for `getCsrfToken()`.

**Example:**

```typescript
// Get a CSRF token (essential for editing)
try {
  const tokensResponse = await wiki.client.getToken({ type: ['csrf', 'watch'] });

  console.log('\n--- Get Tokens Example ---');
  console.log('CSRF Token:', tokensResponse.getCsrfToken().substring(0, 10) + '...');
  console.log('Watch Token:', tokensResponse.getWatchToken().substring(0, 10) + '...');
} catch (error) {
  console.error('Error fetching tokens:', error);
}
```

### Authentication & Editing

These methods are crucial for programmatic interaction with the wiki that involves user accounts and modifying content. For security reasons, using [BotPasswords](https://www.mediawiki.org/wiki/Special:MyLanguage/Help:Bot_passwords) is highly recommended for `login()`.

#### `wiki.login(username: string, password: string): Promise<MediaWikiUser>`

Logs a user into the MediaWiki API. This method manages the session cookies automatically. It first fetches a login token, then attempts to log in. If a second token (challenge token) is required (e.g., for some security setups), it handles that too.

*   **`username`** (`string`): The username of the MediaWiki account. For BotPasswords, this will be in the format `Username@BotPasswordName`.
*   **`password`** (`string`): The password for the account or the BotPassword string.
*   **Returns**: `Promise<MediaWikiUser>`: A promise that resolves to an object containing the logged-in user's `userId` and `userName`.
*   **Throws**: `MediaWikiApiError` or `Error` if login fails (e.g., wrong credentials, network issues).

**Important Note on BotPasswords:**
Using BotPasswords is the most secure and recommended way to authenticate bots or automated scripts. They provide limited permissions (you define what the bot can do) and do not expose your main account password.

**Example:**

```typescript
// Replace with your actual bot username and password
const botUsername = 'YourBotUsername@YourBotPasswordName';
const botPassword = 'your_bot_password_here';

async function performLoginAndCheck() {
  try {
    const user = await wiki.login(botUsername, botPassword);
    console.log('\n--- Login Example ---');
    console.log(`Successfully logged in as: ${user.userName} (ID: ${user.userId})`);
    console.log(`Is client now authorized? ${wiki.isAuthorized()}`); // Checks internal flag
  } catch (error) {
    console.error('Login failed:', error);
  }
}
// performLoginAndCheck(); // Uncomment to run login example
```

#### `wiki.logout(): Promise<boolean | Error>`

Logs out the current user session from the MediaWiki API. This method requires the client to be authorized (logged in) to fetch the necessary CSRF token for logout.

*   **Returns**: `Promise<boolean | Error>`: A promise that resolves to `true` if logout was successful, or rejects with an `Error` if not authorized or logout fails.

**Example:**

```typescript
async function performLogout() {
  // First, ensure you are logged in for this example
  // await wiki.login(botUsername, botPassword); // Uncomment if you are not already logged in

  if (wiki.isAuthorized()) {
    try {
      await wiki.logout();
      console.log('\n--- Logout Example ---');
      console.log(`Successfully logged out.`);
      console.log(`Is client now authorized? ${wiki.isAuthorized()}`);
    } catch (error) {
      console.error('Logout failed:', error);
    }
  } else {
    console.log('\n--- Logout Example ---');
    console.log('Not logged in, cannot log out.');
  }
}
// performLogout(); // Uncomment to run logout example
```

#### `client.editPage(options: MediaWikiQueryEditPageOptions): Promise<MediaWikiQueryEditPageResponseClass>`

Edits a specific wiki page or a section of it. This is a powerful method that requires prior authentication and a valid CSRF token.

*   **`options`** (`MediaWikiQueryEditPageOptions`): An object defining the edit operation:
    *   **`title?`** (`string`): The title of the page to edit. Use this OR `pageid`.
    *   **`pageid?`** (`number`): The ID of the page to edit. Use this OR `title`.
    *   **`text`** (`string`): The new content for the page or section. This is mandatory.
    *   `summary?` (`string`): Optional. An edit summary (comment) to appear in the page history.
    *   `section?` (`string`): Optional. The number of the section to edit.
    *   `minor?` (`boolean`): Optional. Set to `true` to mark the edit as minor.
    *   `bot?` (`boolean`): Optional. Set to `true` to mark the edit as a bot edit (requires `bot` user right).
    *   **Refer to the `MediaWikiQueryEditPageOptions` interface in the source code for more advanced options (e.g., `baserevid`, `createonly`, `appendtext`).**
*   **Returns**: `Promise<MediaWikiQueryEditPageResponseClass>`: A promise that resolves to an instance of `MediaWikiQueryEditPageResponseClass`. This class provides convenient methods to access edit results:
    *   `getResult(): string`: Returns the result status (e.g., `"Success"`).
    *   `getPageId(): number`: Returns the ID of the edited page.
    *   `getNewRevisionId(): number`: Returns the revision ID of the new page version.
    *   `getTitle(): string`: Returns the title of the edited page.
    *   `isWatched(): boolean`: Checks if the page is on the user's watchlist after the edit.

**Convenience `page.edit()` Method:**
The `MediaWikiQueryPageResponseClass` (returned by `wiki.client.page()`) also offers a direct `edit()` method, which automatically populates the `title` or `pageid` for you, simplifying the process.

**Examples:**

```typescript
// Important: Login first for editing examples!
// await performLoginAndCheck(); // Uncomment this line if you haven't logged in yet

// Example 1: Edit a page by title (create or replace content)
async function editExample1() {
  try {
    const editResponse = await wiki.client.editPage({
      title: 'Sandbox', // Use a dedicated sandbox page on your wiki!
      text: 'Hello from mediawiki-sdk! Current timestamp: ' + new Date().toISOString(),
      summary: 'Testing edit from SDK',
      minor: true,
      bot: true // If your bot has the 'bot' flag
    });

    console.log('\n--- Edit Page Example 1 ---');
    console.log('Edit Result:', editResponse.getResult());
    console.log('Page Title:', editResponse.getTitle());
    console.log('New Revision ID:', editResponse.getNewRevisionId());
  } catch (error) {
    console.error('Error editing page:', error);
  }
}
// editExample1(); // Uncomment to run edit example

// Example 2: Append text to an existing page (using page.edit() convenience)
async function editExample2() {
  try {
    // First, get the page object
    const pageToEdit = await wiki.client.page(['Main Page']); // Or any other page you want to append to

    if (pageToEdit.title()) {
      const appendResponse = await pageToEdit.edit({
        appendtext: '\n\n[[Category:SDK Test Pages]]', // Append a category
        summary: 'Adding SDK test category',
        minor: true
      });
      console.log('\n--- Edit Page Example 2 (Append) ---');
      console.log('Append Result:', appendResponse.getResult());
      console.log('New Revision ID:', appendResponse.getNewRevisionId());
    } else {
      console.log('Could not find page for appending.');
    }
  } catch (error) {
    console.error('Error appending to page:', error);
  }
}
// editExample2(); // Uncomment to run append example
```

---

### Other Utility Methods

#### `client.random(): Promise<MediaWikiQueryRandomResponse>`

Retrieves a random page from the wiki. By default, it returns a single page from the main namespace.

*   **Returns**: `Promise<MediaWikiQueryRandomResponse>`: A promise that resolves to the API response object containing the random page details in `response.query.random`.

**Example:**

```typescript
// Get a random page
try {
  const randomResponse = await wiki.client.random();

  if (randomResponse.batchcomplete && randomResponse.query?.random?.length > 0) {
    console.log('\n--- Random Page Example ---');
    const randomPage = randomResponse.query.random[0];
    console.log(`Random Page: ${randomPage.title} (ID: ${randomPage.id}, Namespace: ${randomPage.ns})`);
  } else {
    console.log('Could not fetch a random page.');
  }
} catch (error) {
  console.error('Error fetching random page:', error);
}
```