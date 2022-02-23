## Installing `pdappend`

`pip install pdappend` to your virtual environment.

## Using `pdappend`

Append specific files (`venv` or similar env required)

`pdappend file1.csv file2.csv file3.csv`

Append specific file types in your directory

`pdappend *.csv`

Append all `pdappend`-compatible files in your directory

`pdappend .`

## Supported file types

- csv
- xls
- xlsx: [Not supported in Python 3.6 environments](https://groups.google.com/g/python-excel/c/IRa8IWq_4zk/m/Af8-hrRnAgAJ?pli=1) (downgrade to `xlrd 1.2.0` or convert to `.xls`)

## `pdappend-gui`

Select files manually using your native file-system navigator

`pdappend-gui`

## More

- [Flags](https://github.com/cnpls/pdappend/wiki/Command-line-flags)
- [.pdappend file](https://github.com/cnpls/pdappend/wiki/.pdappend-config-file)