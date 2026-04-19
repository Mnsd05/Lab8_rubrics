# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the project

No build step — all files are plain HTML with embedded CSS and JavaScript. Open any file directly in a browser, or serve locally:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080/<filename>.html`.

## Architecture

Each HTML file is fully self-contained (markup, styles, and script in one file). There are no dependencies, frameworks, or external assets except Unsplash image URLs used in `shop.html`.

### shop.html — e-commerce UI
- Product data is a hardcoded `products` array in the `<script>` block.
- Cart state is a plain `cart` object (`{ [productId]: quantity }`).
- UI updates are done by re-rendering innerHTML (no virtual DOM).
- Key functions: `renderProducts()`, `addToCart()`, `changeQty()`, `updateCartUI()`.

### tictactoe.html — Tic Tac Toe game
- Game state: flat 9-element `board` array, `current` player, `over` flag, `score` object.
- Win detection: iterates `WINS` (8 hardcoded winning index triplets).
- All DOM interaction is via `querySelectorAll('.cell')` event listeners.
