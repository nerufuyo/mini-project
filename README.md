<img src=".github/banner.jpg" alt="RE-FLIX in red and black, with the RE repeated and squeezed towards the left edge like a tape rewinding" width="100%">

# Re-Flix

One page of movies in React, with lists from [TMDB](https://www.themoviedb.org/). Scroll down and you pass:

1. **What is in theaters now**, a full-width poster slider that moves on every 2 seconds
2. **POPULAR MOVIES**, 16 cards with poster, title and year
3. **TOP RATED MOVIES**, another 16

**Press play:** put your TMDB key in `apiKey` in `src/api/Api.js` (the values in `.env` are not read), then `npm install` and `npm start`.

Made with Create React App, Material UI and `react-slick`.

**Scope:** this is the landing page only. The search box, the menu and the footer links are layout for now, there is no movie detail page, and the side padding is set for wide screens.
