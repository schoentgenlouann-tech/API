# TV Show Explorer

TV Show Explorer is a browser-based app for discovering TV shows and actors, exploring episode and cast information, and keeping track of what you want to watch.

![TV Show Explorer interface](screenshots/tv-show-explorer.png)

## Purpose

The app lets you:

- Search TVmaze for TV shows or actors.
- Browse show details, seasons, episodes, and main cast.
- Explore an actor's TV filmography and discover related shows.
- Save favorite shows and organize a watchlist.
- Mark episodes as watched and track progress in the Continue Watching view.

## Process

I started with a basic version that could search for a TV show and show its information. Once that was working, I added features that made it more useful to me, like saving favorites, keeping a watchlist, and tracking episodes I had watched. I also added a way to explore an actor from a show's cast and find other TV shows they appeared in. Since this is a TV show app, actor discovery focuses on TV appearances rather than movies.

## Data collection

Show, episode, cast, actor, and credit information is retrieved from the public [TVmaze API](https://www.tvmaze.com/api) when you use the app. Search terms entered in Explore are sent to TVmaze to retrieve results. Favorites, watch statuses, and watched episode IDs stay in your browser and are not sent to TVmaze or a project server. TVmaze API data is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): credit TVmaze and follow the ShareAlike provision when reusing the data. The app footer links to TVmaze and the license. This is separate from the license for this project's source code.

## Data persistence

Favorites, watch statuses, and watched episode IDs are saved in your browser's `localStorage`. This keeps your lists available on later visits in the same browser, but they are not synced between browsers or devices. TVmaze information is fetched from the API and cached in memory while the page is open.

## User interaction

Use the Explore page to search by show or actor name. Select a result to see its details and related discovery information. Use the navigation to open My Favorites, My Watchlist, or Continue Watching. From a show's page, you can mark episodes watched; in the watchlist, you can set a show to Want to Watch, Currently Watching, Completed, or Dropped.

## Setup

No package installation or build step is required. You need a modern browser and an internet connection to retrieve TVmaze data.

1. Clone the repository:

   ```sh
   git clone https://github.com/schoentgenlouann-tech/API.git
   cd API
   ```

2. Start a local static web server from the project directory. For example, with Python:

   ```sh
   python3 -m http.server 8000
   ```

3. Open the local preview at [http://127.0.0.1:8000](http://127.0.0.1:8000). This URL works only on the computer running the server while it is running; it is not a public deployment.

The app consists of `index.html`, `styles.css`, and `app.js`.

## Learning

Before this project, I wasn't really sure what an API was or how an app gets information from somewhere else. Working on TV Show Explorer helped me understand it by using one: the app asks TVmaze for show and actor information and then displays what comes back.

Some things I learned along the way:

- I learned that coding a feature usually means breaking it into smaller steps, trying them out, and fixing problems as they come up. I didn't need to understand the whole app at once.
- I learned that a page may need to wait for information from the API before it can show everything. For example, show and actor pages can use several related responses, and the app needs to handle cases where a request takes time or fails.
- I used GitHub Copilot to help me understand unfamiliar code and work through questions when I got stuck. I also had to try the changes in the app and check that they did what I expected.

## Limitations and assistance

- The app requires an internet connection and TVmaze's API to search and load catalog information.
- Favorites and watch progress are local to the current browser profile. Clearing browser storage removes them.
- Catalog information depends on TVmaze's coverage and may be incomplete or change over time.
- GitHub Copilot assisted in preparing this README. TVmaze is the external data service; no external source code or additional runtime dependencies are required by the project.
