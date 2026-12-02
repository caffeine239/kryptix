# Page navigation

`_Layout.cshtml` keeps the navigation, wallet, chat and shared dialogs mounted. Internal links fetch the MVC response and replace only `.stake-main > .stake-content`. History, page titles, navigation selection, focus and scroll positions update without a document reload. External links, downloads and modified clicks keep their browser behavior.

Page-specific styles use `data-page-style`. Page-specific scripts belong in the view's `Scripts` section with `type="application/x-page-script"`; the layout supplies the page script container. Shared services are loaded once outside that container. JSON script elements remain `application/json`.

`page-navigation.js` executes page scripts in a disposable scope. Scoped document/window listeners, timers, animation frames and observers are removed when navigating away. The scoped document retains the outgoing content for asynchronous callbacks rather than selecting elements from the next page. GET requests can be cancelled; submitted financial writes are allowed to finish.

Use `pageScope.onDispose(callback)` for resources such as SignalR connections, audio contexts or auto-play flags. After an asynchronous game request, check `pageScope.alive` before continuing a round or starting an animation. Refresh the shared wallet when a submitted wager finishes after leaving a game.

Shared code can listen for `page:navigated`. Use `window.pageNavigation.navigate(url)` for programmatic navigation. Normal internal anchors are intercepted automatically. Initialization failures are logged, and failed navigation leaves the current content available with a retry action.

The local `.local-runtime/dynamic-navigation-ui.mjs` regression covers document/shell identity, history, mobile grids, library membership, affiliate accordions, all game initializers, resource cleanup, delayed wager responses, bonus links and admin navigation. Run it through the disposable-account wrapper `.local-runtime/run-crypto-api-ui.ps1`.
