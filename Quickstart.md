## Install
> PyPI package is not available yet

### Clone the repository
```bash
git clone https://github.com/manucabral/pybrinf.git
```

## Get started
First step, you need to initialize the package.

```py
from pybrinf import Brinf

brinf = Brinf()
brinf.init()
```

Now, you can choose to use a installed browser or your default browser.

```py
# use default browser
browser = brinf.default_browser

# use another installed browser
browser = brinf.browser('edge')
```
if you want to know what browsers are supported, [click here](https://github.com/manucabral/pybrinf/wiki#supported-browsers)

### Important
if you have changed the local path of the browser you need to set it.
```py
# setting local path
browser.set_local_path('path')

# setting executable path
browser.set_app_path('path')
```

## Downloads
Let's get all downloads from all installed browsers.

Important! Apply limit if you don't want performance issues.
```py
downloads = brinf.downloads()
for download in downloads:
    print(download.url, download.browser)
```
You can apply a limit and offset or exclude browsers
```py
# apply limit, offset and exclude chrome and edge browsers
downloads = brinf.downloads(limit=10, offset=5, exclude=['chrome', 'edge'])
# exclude only chrome browser
downloads = brinf.downloads(exclude='chrome')
```


