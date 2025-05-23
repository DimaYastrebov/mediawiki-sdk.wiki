## ❓ FAQ & Tips

This section addresses common questions, potential pitfalls, and provides best practices to help you make the most of `mediawiki-sdk`.

### General Questions

#### Q: How can I interact with a specific wiki (e.g., Fandom, my custom wiki)?
**A:** When initializing the `MediaWiki` client, always provide the correct `baseURL` for your target wiki's API endpoint. It usually ends with `/w/api.php` or just `/w`.

```typescript
const fandomWiki = new MediaWiki({
  baseURL: 'https://community.fandom.com/api.php' // Example for a Fandom wiki
});

const myCustomWiki = new MediaWiki({
  baseURL: 'https://mywiki.example.com/w/api.php' // Your own wiki
});
```

#### Q: Why are some methods `wiki.client.*` and some just `wiki.*`?
**A:** Methods under `wiki.client.*` (e.g., `wiki.client.page()`, `wiki.client.search()`) are direct wrappers around specific MediaWiki API actions. Methods directly on the `wiki` instance (e.g., `wiki.login()`, `wiki.logout()`, `wiki.isLoggedIn()`) manage the client's overall state, authentication, or provide debugging information.

### Authentication & Editing

#### Q: My `wiki.login()` call fails. What's wrong?
**A:**
1.  **Incorrect Credentials:** Double-check your `username` and `password`.
2.  **Two-Factor Authentication (2FA):** If your MediaWiki account has 2FA enabled, you **must** use a [BotPassword](https://www.mediawiki.org/wiki/Special:MyLanguage/Help:Bot_passwords) instead of your main account password. BotPasswords are designed for API access and bypass 2FA challenges.
3.  **Rate Limits:** Too many failed login attempts can trigger temporary rate limits. Wait a few minutes and try again.
4.  **API Errors:** Check the `error.code` and `error.info` from the `MediaWikiApiError` for specific details like `WrongPassword` or `Throttled`.

#### Q: Why should I use BotPasswords for my bot/script?
**A:**
*   **Security:** They have limited permissions you define (e.g., "only edit pages," "only upload files"), minimizing risk if compromised.
*   **2FA Compatibility:** They work seamlessly with accounts that have 2FA enabled, unlike your main password.
*   **Auditability:** Edits made with a BotPassword can be easily identified in recent changes.

#### Q: I logged in, but my `client.editPage()` call fails.
**A:** You need a valid CSRF token for editing. The `client.editPage()` method is smart enough to **automatically fetch this token for you internally**, so you don't have to worry about it, just ensure your login was successful. (If, for some advanced use cases, you were to manually construct an `action=edit` request using `client.query()` or `fetchData`, you would then need to fetch the token first yourself using `wiki.client.getToken({ type: ['csrf'] })`.)

### Data Retrieval & Parsing

#### Q: How do I get *all* results from a query that uses pagination?
**A:** The MediaWiki API uses `continue` tokens for pagination. `mediawiki-sdk` provides the `continue` object in the response (e.g., `response.continue`). You need to implement a loop that passes these tokens back into subsequent `client.query()` calls until no `continue` object is returned. Refer to the [Handling API Continuations (Pagination)](https://github.com/DimaYastrebov/mediawiki-sdk/wiki/Advanced-Usage#handling-api-continuations-pagination) section in **Advanced Usage** for a detailed example.

#### Q: The wrapper classes (e.g., `MediaWikiQueryPageResponseClass`, `MediaWikiQueryUserInfoResponseClass`) don't expose all the data I need. How can I get more?
**A:** The wrapper classes provide convenient methods for commonly accessed data. However, they also expose the full, raw API response object. You can access it directly:

*   For `MediaWikiQueryPageResponseClass`, the raw query data is in `response.query.pages`.
*   For `MediaWikiQueryUserInfoResponseClass`, it's in `response.query.userinfo`.
*   For `MediaWikiQueryTokensResponseClass`, it's in `response.query.tokens`.

**Example:**
```typescript
const pageResponse = await wiki.client.page(['Main Page']);
const pageId = Object.keys(pageResponse.query.pages)[0];
const rawPageDetails = pageResponse.query.pages[pageId];

console.log('Raw page details:', rawPageDetails);
console.log('Page content model:', rawPageDetails.contentmodel);
console.log('Page language:', rawPageDetails.pagelanguage);
// etc.
```

#### Q: When should I use `client.query()` versus specific methods like `client.page()` or `client.search()`?
**A:**
*   Use specific methods (`client.page()`, `client.summary()`, `client.search()`, etc.) for common tasks. They are simpler to use, have fewer required parameters, and often return convenient wrapper classes.
*   Use `client.query()` when you need more granular control, want to combine multiple `prop`, `list`, or `meta` modules in a single request, or when you need to use less common API parameters not exposed by the convenience methods. It provides direct access to the full `action=query` module.

### Performance & Debugging

#### Q: How can I debug API requests or see the full response?
**A:**
*   Use `try...catch` blocks with `MediaWikiApiError` to catch and inspect errors, including HTTP status, MediaWiki error codes, and raw response text/data.
*   Set `servedby: true` in `MediaWikiOptions` during client initialization to get the server name in the response.
*   Use `wiki.getDebugInfo()` or `wiki.getCookies()` to inspect the client's internal state.

#### Q: Are there any rate limits on the MediaWiki API?
**A:** Yes, the MediaWiki API has rate limits to prevent abuse. If you make too many requests too quickly, your requests might be temporarily blocked or throttled (resulting in 429 "Too Many Requests" HTTP status or specific API errors). Implement retry logic with exponential backoff if you plan to make many requests in rapid succession. The `client.userInfo().getUserInfo().ratelimits` might give you some insight into these limits.

#### Q: How can I contribute to `mediawiki-sdk` or report issues?
**A:** We welcome contributions! Please visit the [GitHub repository](https://github.com/DimaYastrebov/mediawiki-sdk) to report bugs, suggest features, or submit pull requests. Your feedback helps make the SDK better for everyone.