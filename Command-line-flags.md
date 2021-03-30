## Flags

You can use flags with `pdappend` from the command line.

`pdappend . --this-is-a-flag="value for my flag"`

- `--sheet-name`: specify a specific sheet in excel files (default is `"Sheet1"`)
- `--header-row`: specify the column row in files (default is `0`)
- `--excel-header-row`: specify the column row in excel files (default is `None`)
- `--csv-header-row`: specify the column row in csv files (default is `None`)
- `--save-as`: specify the file type for the appended result (default is `"csv"`; `"csv"`, `"xls"`, `"xlsx"`, `"excel"`)
- `--show`: used to show files being appended (no value needed, just add `--show`)