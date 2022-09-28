The Brinf class that allows you to get information about your default browser or another installed browser.

## Properties
_class_ pybrinf.**Brinf**
- ### `supported_browsers`
  Get the list of supported browsers.

  **Returns** -> [str]
- ### `default_browser`
  Get the default browser instance.

  **Returns** -> [Browser]()
## Methods
- ### `init()`
  Initializes the package, must be called before using any other methods of the class.

  **Returns** -> _None_
- ### `reset()`
  Resets the Brinf instance.

  **Returns** -> _None_
- ### `installed_browsers()`
  Get a list of all installed browsers in your system.
  
  **Returns** -> list[[Browser]()]
- ### `history()`
  Get the history of all browsers.

  IMPORTANT: Limit the number of results to avoid performance issues.

  **Arguments**
  - reverse _(bool)_: If True, the history will be sorted in reverse order.