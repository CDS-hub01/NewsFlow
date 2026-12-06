# NewsFlow | Live World News Dashboard

NewsFlow is a responsive news dashboard built with HTML5, CSS3, and vanilla JavaScript. It retrieves headlines and search results from NewsAPI and presents them in an editorial-style interface with category browsing, article cards, and a breaking-news ticker.

The project demonstrates practical frontend development skills, including REST API integration, asynchronous JavaScript, dynamic DOM rendering, pagination, responsive layouts, and browser-based preference storage.

## Features

### News discovery
- Fetch top headlines by category from NewsAPI.
- Browse General, Technology, Business, Sports, Health, and Science categories.
- Search for news topics and keywords.
- Display a featured top story.
- Render article cards with source, title, description, and image when available.
- Show a scrolling breaking-news headline ticker.

### Data and request handling
- Make asynchronous API requests with the Fetch API and `async/await`.
- Load additional articles using page-based pagination.
- Refresh news automatically every five minutes.
- Show loading, empty, and error states.
- Retry failed requests.
- Display the time of the latest successful update.

### Interface and preferences
- Responsive desktop and mobile layouts.
- Light and dark themes.
- Save theme preference with `localStorage`.
- Restore the previously selected news category.
- Mobile hamburger navigation.
- Fallback presentation when an article image is unavailable.

## Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Responsive layouts, typography, and themes |
| Vanilla JavaScript (ES6+) | Application logic and interactions |
| Fetch API | Asynchronous HTTP requests |
| NewsAPI | News headlines and search results |
| localStorage | Persist theme and category preferences |
| Font Awesome | Interface icons |
| Google Fonts | Playfair Display and Inter typography |

## Project structure

```text
NewsFlow/
├── index.html   # Dashboard structure and content
├── style.css    # Layout, responsive styles, and themes
├── script.js    # API requests, rendering, and interactions
└── README.md    # Project documentation
```

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/CDS-hub01/NewsFlow.git
   ```

2. Open the cloned folder in your code editor.
3. Configure NewsAPI access as described in the security section below.
4. Run the project using a local development server, such as the Live Server extension in Visual Studio Code.
5. Open the local URL in your browser.

The project does not require a frontend framework or build step.

## How it works

1. On startup, the application restores the saved theme and news category.
2. It builds a NewsAPI request for the selected category or search query.
3. The Fetch API retrieves the response asynchronously.
4. JavaScript processes the returned article data and renders the featured story, article cards, and ticker.
5. Users can change categories, search, load more results, retry failed requests, and switch themes.
6. A timer requests refreshed news every five minutes while the page remains open.

Category requests use NewsAPI top headlines for the United States. Search requests use the NewsAPI everything endpoint and request English-language results.

## API configuration and security

NewsFlow depends on [NewsAPI](https://newsapi.org/) for article data. The current implementation includes an API key directly in `script.js`.

**Treat the existing key as exposed.** A key included in browser-delivered JavaScript can be inspected by anyone, especially in a public repository. Revoke or regenerate the exposed key through your NewsAPI account. Do not commit a replacement private key to frontend code.

For a production deployment, move authenticated NewsAPI requests to a backend or serverless function and store the key in server-side environment variables. A frontend environment variable is not a secret if its value is included in the browser bundle.

NewsAPI availability, article coverage, images, rate limits, and access restrictions depend on the provider and the API plan. The dashboard cannot guarantee that every article or image will be available.

## Current limitations

NewsFlow is a frontend portfolio project, not a production news publishing service.

- **No backend or database:** The application does not maintain its own server-side data store.
- **Exposed API credential:** The current client-side integration contains a NewsAPI key that should be rotated and moved behind a server-side integration.
- **Browser-only preferences:** Theme and selected category are stored locally in the current browser.
- **External content dependency:** News headlines, descriptions, images, and availability depend on NewsAPI.
- **No user accounts:** There is no sign-in system or cross-device preference synchronisation.

## Learning objectives

This project provides practice with:

- Integrating a REST API into a frontend application.
- Using `fetch()`, promises, and `async/await`.
- Handling loading, empty, and error states.
- Rendering API data dynamically in the DOM.
- Processing arrays of objects.
- Implementing category selection, search, and pagination.
- Persisting interface preferences with `localStorage`.
- Building responsive layouts and interactive controls.

## Author

**Christian Sokari**

Frontend Developer | HTML, CSS & JavaScript

- GitHub: [@CDS-hub01](https://github.com/CDS-hub01)

---

NewsFlow was built as part of my frontend development portfolio.
