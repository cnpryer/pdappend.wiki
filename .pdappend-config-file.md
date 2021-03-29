# `.pdappend`

`pdappend` also can be configured by using a `.pdappend` file in your directory.

```
ONE_CONFIG=one value
ANOTHER_CONFIG=another value
WOW_CONVENIENT=I know
```

- `SHEET_NAME`: specify a specific sheet in excel files (default is `"Sheet1"`)
- `HEADER_ROW`: specify the column row in files (default is `0`)
- `EXCEL_HEADER_ROW`: specify the column row in excel files (default is `None`)
- `CSV_HEADER_ROW`: specify the column row in csv files (default is `None`)
- `SAVE_AS`: specify the file type for the appended result (default is `"csv"`; `"csv"`, `"xls"`, `"xlsx"`, `"excel"`)