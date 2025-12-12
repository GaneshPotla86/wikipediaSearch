# Wiki Search App

A simple client-side Wikipedia-like search app built with HTML, CSS (Bootstrap) and vanilla JavaScript. Users can type a keyword and press Enter to fetch search results from the public API `https://apis.ccbp.in/wiki-search` and display them in a clean, responsive list.

---

## Features

* Search Wikipedia-like content by keyword.
* Clean UI using Bootstrap 4 for responsiveness.
* Loading spinner while results are fetched.
* Results show title, URL and short description.
* Opens results in a new tab.

---

## Live Demo

> If you host the files (for example on GitHub Pages), open `index.html` in the browser and try searching.

---

## Project Structure

```
wiki-search/
├─ index.html        # Main HTML file
├─ styles.css        # Custom CSS
└─ script.js         # JavaScript (behavior & API calls)
```

---

## Prerequisites

* A modern browser (Chrome, Firefox, Edge, Safari)
* Internet connection (the app calls `https://apis.ccbp.in/wiki-search`)

---

## How to Run Locally

1. Clone this repository:

```bash
git clone <your-repo-url>
cd wiki-search
```

2. Open `index.html` in your browser (double-click or use a simple HTTP server for best results):

```bash
# using Python 3 built-in server (optional but recommended)
python -m http.server 8000
# then open http://localhost:8000 in the browser
```

3. Type a keyword in the search box and press `Enter`.

---

## HTML

* `index.html` contains the Bootstrap links, the search input (`#searchInput`), a hidden spinner (`#spinner`) and the results container (`#searchResults`).

---

## CSS

* Place your custom styles in `styles.css` and import Google Fonts if needed. The provided styles use `Roboto` as the default font and a few utility classes to style the header, input and results.

---

## JavaScript Behavior

* `script.js` attaches a `keydown` listener to `#searchInput`. When the `Enter` key is pressed, it:

  1. Shows the spinner and clears previous results.
  2. Calls `https://apis.ccbp.in/wiki-search?search=<query>` with `fetch()`.
  3. Parses the JSON response and renders each search result using helper DOM functions.

* Each result contains:

  * Clickable title (opens in new tab)
  * Clickable URL (opens in new tab)
  * Short description

---

## API

* This project uses the free `https://apis.ccbp.in/wiki-search` endpoint. The response is expected to be JSON with a `search_results` array. Each item should contain `title`, `link`, and `description` fields.

---

## Notes & Improvements

* Error handling: currently basic — consider showing user-friendly messages when the network fails, when the API returns an error, or when there are no results.
* Accessibility: add `aria-live` regions to announce results and ensure keyboard focus handling.
* Debounce input and add a search button for mobile users.
* Add unit tests and linting for maintainability.

---

## License

This project is open-source — feel free to use, modify or adapt. Add your preferred license (e.g., MIT) in `LICENSE` if required.

---

## Author

Your Name — replace this with your name and contact details (email/GitHub link) before pushing to Git.

---

### Quick Copy-Paste

Copy the contents of this file to `README.md` at the root of your project before pushing to Git.
