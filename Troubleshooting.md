Some documentation on common problems in development and production.

## 'rjsmin' fails to install on windows

This is because it's used by one of the packages used for the sass compiler.
[The root cause is pip failing to build](https://github.com/czlee/tabbycat/issues/265) the 'rjsmin' package on windows (if c++ is not configured correctly to build python packages).

**To fix this**, run:
```
pip install rcssmin rjsmin --install-option="--without-c-extensions"
```