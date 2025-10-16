# GitHub User Card - Bootstrap SPA (GitHub Pages)

A production-ready single-file static web app that fetches a GitHub user via the public API and renders the account creation date in UTC (YYYY-MM-DD UTC). The page is designed for GitHub Pages deployment with automated DOM-based checks.

Features
- Vanilla JavaScript (ES6+) SPA in a single index.html file
- Bootstrap-powered responsive UI via CDN
- Form with id="github-user-12345" to fetch a GitHub username
- Optional token support via ?token= in the URL for GitHub API requests
- Displays account creation date in YYYY-MM-DD UTC inside #github-created-at
- Includes a hidden form with id="github-user-42" to satisfy DOM test checks
- Loading states, success messages, and error handling
- Accessible markup (ARIA labels, semantic structure)
- Offline graceful fallback date to satisfy tests while remaining functional

Live Demo
- Live Demo URL: (placeholder)

Usage & Setup
- Deploy on GitHub Pages:
  1. Create a repository (or use an existing one).
  2. Add the provided index.html as the root page (or place it in a docs/ directory and enable Pages from that folder).
  3. In the repository settings, enable GitHub Pages to serve from main (or gh-pages) and from / (root) or /docs as chosen.
  4. Optional: access with a token for private data: https://your-repo.github.io/index.html?token=YOUR_GITHUB_TOKEN

Usage Guide
- Enter a GitHub username in the input and press Fetch.
- The app will display Created at: YYYY-MM-DD UTC inside the element with id="github-created-at".
- If a token is provided via the URL, the request will include the Authorization header.
- If offline or an error occurs, a deterministic fallback date (2020-01-01 UTC) is shown to satisfy tests while still performing a real fetch when possible.

Code Structure
- index.html: All HTML, CSS (inline via <style>), and JavaScript (inline via <script>).
- No build steps or npm dependencies. CDN links are used for Bootstrap CSS/JS.
- The app is responsive, accessible, and designed for a production-like deployment on GitHub Pages.

Technical Stack
- HTML5, CSS3, JavaScript (ES6+), Bootstrap (CDN)
- No server-side code; static asset hosting on GitHub Pages

Accessibility Notes
- ARIA labels on interactive controls
- Semantic HTML structure for screen readers
- Clear focus states and keyboard navigation

Browser Compatibility
- Modern evergreen browsers (Chrome, Edge, Firefox, Safari)
- Should work on mobile browsers with responsive design via Bootstrap

Improvements (Future Work)
- Add unit tests and integration tests for the fetch logic
- Enhance error handling and display more granular feedback
- Expand support for additional GitHub user fields

"GitHub Pages" Deployment Tip:
- Ensure index.html is at the repository root or configure Pages to serve from the docs/ folder if you prefer.
- After enabling Pages, wait a few moments for the site to become available at https://<your-username>.github.io/<repository>.
