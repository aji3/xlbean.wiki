# Overview

The most standard way to read excel sheet is to follow the 2 steps below:

1. Define Read Definition into Excel sheet
2. Use `org.xlbean.reader.XlBeanReader#read` to get a Map object with the defined data

## STEP 1. Define Reading Definition into Excel sheet

1. Define name for each column of table in Excel sheet.

    Define **"YOUR_TABLE_NAME#YOUR_COLUMN_NAME"** on the row 1 of the corresponding column.

2. Mark the row which the data of the table starts from.

    Input **"YOUR_TABLE_NAME#~(tilda)"** on the column 1 of the corresponding row.

3. Mark the sheet as the target to be loaded by this utility.

    Input **"####"** on R1C1.

    ![Example of excel sheet](https://user-images.githubusercontent.com/23234132/29244923-4f5cba56-8002-11e7-929d-617a9ea38d83.png "Example of Excel Sheet")

## STEP 2. Write Java Code

```java
InputStream in = new FileInputStream("example/presidents.xlsx");
XlBeanReader reader = new XlBeanReader();
XlBean bean = reader.read(in);

XlList list = bean.beans("presidents");
// List filled with Map of String
System.out.println(list.get(0).get("name")); // John F. Kennedy
System.out.println(list.get(0).get("dateOfBirth")); // 1917-05-29T00:00:00.000

// The map can be mapped to Class
List<President> presidents = bean.listOf("presidents", President.class);
```

# List of Functions


