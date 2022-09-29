The Brinf class that allows you to get information about your default browser or another installed browser.

## Properties
_class_ pybrinf.**Brinf**
- ### `supported_browsers`
  Get the list of supported browsers.

  **Returns** -> [str]
- ### `default_browser`
  Get the default browser instance.

  **Returns** -> _class_ pybrinf.[Browser]()
## Methods
- ### `init()`
  Initializes the package, must be called before using any other methods of the class.

  **Returns** -> _None_
- ### `reset()`
  Resets the Brinf instance.

  **Returns** -> _None_
- ### `installed_browsers()`
  Get a list of all installed browsers in your system.

  **Returns** -> [_class_ pybrinf.[Browser]()]

- ### `browser()`
  Get a browser instance from the name.

  If the browser is not installed, it will raise an exception.
  
  **Arguments**
  - name _(str)_: The name of the browser.

  **Returns** -> _class_ pybrinf.[Browser]()

- ### `history()`
  Get the history of all installed browsers.

  IMPORTANT: Limit the number of results to avoid performance issues.

  **Arguments**
  - reverse _(bool)_: If True will be sorted in reverse order.
  - exclude _(str, list[str])_: Exclude especific browsers from the history.
  - limit _(int)_: The maximum number of history items for each browser.
  - offset _(int)_: The offset of the history items for each browser.

  **Returns** -> [_class_ pybrinf.item.[History]()]

- ### `downloads()`
  Get the downloads of all installed browsers.

  IMPORTANT: Limit the number of results to avoid performance issues.

  **Arguments**
  - reverse _(bool)_: If True will be sorted in reverse order.
  - exclude _(str, list[str])_: Exclude especific browsers from the downloads.
  - limit _(int)_: The maximum number of download items for each browser.
  - offset _(int)_: The offset of the download items for each browser.

  **Returns** -> [_class_ pybrinf.item.[Downloaded]()]
