![Grid Layout](https://raw.githubusercontent.com/ezra-bible-app/ezra-bible-app/master/images/grid_layout.png)

The main application layout in `index.html` is based on [CSS grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout).

- `<div id="app-container">` serves as the main grid container and defines template areas.
- |--- `<main class="content">` serves as the main tab container with Bible text, search results or verse list content in each tab.
- |--- `<aside id="tool-panel">` is a container for quick reference info such as tag list and Strong's dictionary.
- |--- `<footer id="detail-panel">` is a container for detailed information regarding selected verse (interlinear view) or clicked Cross reference link.

Please note, that each tab in `<main class="content">` has a subgrid for layout in that particular tab.
Tool panel in portrait mode will be displayed on the bottom of the screen.
