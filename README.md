# NewsFlow — Live World News Dashboard

NewsFlow is a responsive news dashboard built with HTML5, CSS3, and vanilla JavaScript. It retrieves news articles from the NewsAPI service and presents them through a clean, editorial-inspired interface.

The project demonstrates practical frontend development skills, including asynchronous JavaScript, REST API integration, dynamic DOM rendering, responsive design, and browser-based preference storage.

## Features

### News Discovery
- Retrieve news articles through the NewsAPI REST API.
- Browse news by category.
- Search for specific news topics.
- Display a featured top story.
- Render article cards dynamically.
- Display a breaking-news headline ticker.

### Dynamic Content
- Asynchronous API requests using `fetch()` and `async/await`.
- Process API responses using JavaScript array methods.
- Load additional articles through pagination.
- Automatically refresh news every five minutes.
- Display loading, empty, and error states.
- Retry failed requests.

### User Interface
- Responsive desktop and mobile layouts.
- Light and dark theme switching.
- Save theme preferences using `localStorage`.
- Save the previously selected news category.
- Mobile hamburger navigation.
- News images with fallback handling.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Responsive styling and layouts |
| JavaScript ES6+ | Application logic and interactions |
| Fetch API | External news data retrieval |
| NewsAPI | News content provider |
| localStorage | Persist theme and category preferences |
| Font Awesome | Interface icons |
| Google Fonts | Typography |

## Project Structure

```text
NewsFlow/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/CDS-hub01/NewsFlow.git
```

### 2. Open the project

Open the cloned folder in Visual Studio Code.

### 3. Configure the NewsAPI integration

NewsFlow requires a valid NewsAPI key to retrieve news articles.

**Important security note:** The current frontend implementation contains an API key in client-side JavaScript. Because this repository is public, treat that key as exposed and revoke or regenerate it in your NewsAPI account. Do not put a replacement private key in frontend code. For a secure deployment, route requests through a backend or serverless function that keeps the key private.

### 4. Run locally

Use the Visual Studio Code Live Server extension or another local development server to open `index.html`.

## How It Works

1. The application initializes its interface and restores saved preferences.
2. JavaScript constructs a NewsAPI request based on the selected category or search query.
3. The Fetch API retrieves the response asynchronously.
4. JavaScript processes the returned articles and dynamically renders the content.
5. Users can search, switch categories, load more articles, and change themes.
6. The dashboard automatically requests updated news at five-minute intervals.

## Important Limitations

NewsFlow is a frontend portfolio project.

- **API dependency:** News retrieval depends on the availability and access limits of NewsAPI.
- **API key security:** The current implementation exposes its API key in client-side JavaScript. Revoke or regenerate the exposed key. A backend or serverless proxy is recommended for secure deployment.
- **No backend:** The application does not currently have its own server or database.
- **Browser storage:** Theme and category preferences are stored locally in the browser.
- **External content:** Article availability, images, and descriptions depend on the external news provider.

## Learning Objectives

This project demonstrates practical experience with:

- REST API integration.
- JavaScript asynchronous programming.
- Fetch API and error handling.
- Dynamic DOM manipulation.
- Array methods and data processing.
- Browser storage.
- Responsive web design.
- Event handling and interactive UI development.

## Author

**Christian Sokari**

Frontend Developer | HTML, CSS & JavaScript

GitHub: [@CDS-hub01](https://github.com/CDS-hub01)

---

Thanks for exploring NewsFlow!
