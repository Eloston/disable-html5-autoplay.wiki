Here are the explanations for settings in manifest.json for the latest release

###Permissions
* `webNavigation` - Used to detect when a tab switched pages, so my extension can reset its state for that tab and run content scripts.
* `<all_urls>` - Used to run content scripts via `chrome.tabs.executeScript`
* `storage` - Used to have access to the local storage
* `unlimitedStorage` - Used to have unlimited local storage, so the Mode Rules List won't be restricted in length.

###Background script
* `"persistent": true` is used so the extension can keep track of the tab states and Mode settings.
