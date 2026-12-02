# BookBloom — AI Book Learning Studio

**Built by Jyothi Banday**  
*Read • Understand • Remember*

BookBloom is a responsive book discovery and learning workspace designed for desktop, tablet and mobile browsers.

## Features
- Search books using the Google Books catalogue API
- Open catalogue details, previews and Open Library search results
- Save books to a browser-local bookshelf
- Reading room for finding legitimate reading and preview links
- Mind map starter generator from user-provided topics and notes
- Flashcard deck builder with flip-card interaction
- Three-panel comic storyboard creator
- Structured summaries from user-provided notes/text
- Mini quiz preparation from question-and-answer notes
- Local notes and highlights
- Chat interface prepared for a secure AI backend
- Responsive mobile navigation and dashboard

## Publish with GitHub Pages
1. Create or open a GitHub repository.
2. Upload `index.html` to the repository root.
3. Commit the change to the branch configured for GitHub Pages (commonly `main`).
4. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Open the Pages URL shown by GitHub after deployment.

## Important implementation notes
- Book discovery calls the public Google Books API from the browser.
- Book access depends on catalogue availability, publisher rights, preview restrictions, country and library permissions. The app links to legitimate catalogue/preview sources and does not bypass paywalls.
- Bookshelf and notes use browser `localStorage`; they remain on that browser/device and are not synced across devices.
- The mind map, flashcard, comic storyboard, summary and quiz tools currently provide client-side starter functionality using content entered by the user.
- **Live ChatGPT answers, AI-generated book-specific summaries/mind maps/flashcards/comics, generated comic artwork, accounts and cross-device sync require a secure backend.** Do not place an OpenAI/API key in `index.html` or any public GitHub repository.
- For copyright-respecting use, supply notes, public-domain text, licensed content or excerpts the user is authorised to use. The app should not reproduce entire copyrighted books.

## Suggested next phase
Connect a secure backend with authentication, per-user storage, AI model calls, source-grounded generation, image generation for comics, export options (PDF/PNG/Anki), and rate limiting.
