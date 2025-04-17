Build command for the library build
```yaml
echo "prebuild skipped"
make clean distclean
make DESTDIR=~/obj install install-rubywrap install-pywrap