![Grid Layout](https://raw.githubusercontent.com/ezra-bible-app/ezra-bible-app/master/images/grid_layout.png)

The main application layout in `index.html` is based on [CSS grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout).

- `<div id="app-container">` serves as the main grid container and defines template areas.
- |--- `<main class="content">` serves as the main tab container with Bible text, search results or verse list content in each tab.
- |--- `<aside id="tool-panel">` is a container for quick reference info such as tag list and Strong's dictionary.
- |--- `<footer id="detail-panel">` is a container for detailed information regarding selected verse (interlinear view) or clicked Cross reference link.

Please note, that each tab in `<main class="content">` has a subgrid for layout in that particular tab.
Tool panel in portrait mode will be displayed on the bottom of the screen.

## Tool panel registration

Tool panels are listed in registration order in
[`tool_panels.js`](../app/frontend/components/tool_panel/tool_panels.js). Add a
JavaScript module to that list to provide a panel without editing HTML files.
The module exports an object with:

- `id`: unique panel ID, matching the root element of `markup`.
- `event`: event published when the panel is opened or closed.
- `title`: i18next key for the button tooltip.
- `icon`: Font Awesome classes for the button.
- `markup`: HTML string with exactly one root element.
- Optional `buttonId`, `defaultOpen`, and `hidden` button settings.
- Optional `initialize(appController)` function. For new panels it is called
  after the application controllers have been initialized, and may return a
  promise. Existing panels with inter-controller dependencies initialize
  earlier in their established order.

The registry renders the panels before document localization. To configure
availability programmatically:

```javascript
const toolPanels = require('./components/tool_panel/tool_panels.js');
await toolPanels.setEnabled('dictionary-panel', false);
const available = toolPanels.isEnabled('dictionary-panel');
await toolPanels.setEnabled('dictionary-panel', true);
```

Disabling a panel hides its button and prevents opening it. If it was selected,
the first available panel is selected, or the tool area closes if none remain.
Controllers and markup remain initialized so shared application services keep
working; this API does not unload panel resources. Changes are serialized and
saved as disabled panel IDs in `disabledToolPanels`. Unknown saved IDs are
preserved, and newly registered panels are enabled by default. Storage failures
are reported to the caller. Note-file feature visibility and temporary
context-dependent button disabling remain separate from this setting.
