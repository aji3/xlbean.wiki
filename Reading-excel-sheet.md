# Overview

Standard way to read excel sheet is to follow the 2 steps below:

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

# Other Features

Check [HERE](https://github.com/aji3/xlbean/tree/develop/src/test/java/org/xlbean/example) for the actual code examples and check [HERE]() for the Excel examples.

## Read Individual Cell (non-table cell)

Define name of the cell in both row 1 and the column 1 of the cell.

<img width="583" alt="example_excel_single_item_1" src="https://user-images.githubusercontent.com/23234132/29818012-5a50272c-8cf5-11e7-8e79-98f05eee87c6.PNG">

```java
InputStream in = new FileInputStream("example/presidents.xlsx");
XlBeanReader reader = new XlBeanReader();
XlBean bean = reader.read(in);

// Get the value of the individual cell
String name = bean.string("name");
System.out.println(name);// United States of America
```

## Read Multiple Tables and/or Cells

To define multiple definitions in one cell, **connect the definition by comma** as shown in the diagram above.

## Define Nested Beans

As shown in the image for "Reading Individual Cell", nested bean can be defined by connecting each layer by periods.
This can be read from Java program like following.

```java
InputStream in = new FileInputStream("example/presidents.xlsx");
XlBeanReader reader = new XlBeanReader();
XlBean bean = reader.read(in);

// Get value defined as Map
XlBean stats = bean.bean("stats");
System.out.println(stats.string("totalArea"));// 9833520.0
System.out.println(stats.string("gdp"));// 18558000000000000
```

## Multiple Sheets in 1 Workbook

When a Workbook has multiple sheets, all the sheets with "####" defined in R1C1 will become the target of the xlbean. In other words, as long as R1C1 kept blank, the sheet will not be loaded so that you don't have to remove sheets in order to have better performance on loading.

If the target sheets has columns with the same name, they will be loaded by the rule below:

* Individual cell - The value to be loaded last will be returned.
* Table - All the values will be put into the result list.

## Options

In consequence of the characteristics of Excel or [Apache POI](https://poi.apache.org/) which this library wraps, data loaded into the program might be different from the expression on the Excel sheet.

For instance, table shown in the example below will have different values for the left and right column.

<img width="471" alt="example_excel_option" src="https://user-images.githubusercontent.com/23234132/29818705-8c904700-8cf8-11e7-8077-6d0a237df149.PNG">

```
InputStream in = new FileInputStream("example/optionExample.xlsx");
XlBeanReader reader = new XlBeanReader();
XlBean bean = reader.read(in);

XlList noOptionTable = bean.beans("noOptionTable");
System.out.println(noOptionTable.get(0).get("defaultCellType"));// 0.0
System.out.println(noOptionTable.get(0).get("stringCellType")); // 0

System.out.println(noOptionTable.get(1).get("defaultCellType"));// 1.0
System.out.println(noOptionTable.get(1).get("stringCellType")); // 1
```

This is because on the left column Excel treat the value as **Number** and on the right it is **String**.

To control the case like this, xlbean has a **concept of "options" to add behavior to each definition.**

For this specific case, this can be controlled by using **type** option shown below.

### Option：type - Specify the way to read the cell

Available types：
* **string** - Force to load value as String. Format of the String follow the specification of `org.apache.poi.ss.usermodel.DataFormatter` of Apache POI. There are known issue on formatting Date type.

<img width="575" alt="example_excel_option_1" src="https://user-images.githubusercontent.com/23234132/29819102-22e46f78-8cfa-11e7-83f6-b8b2d9a50495.PNG">

```java
XlList optionTable = bean.beans("optionTable");
System.out.println(optionTable.get(0).get("defaultCellType"));// 0 <= Loaded as String
System.out.println(optionTable.get(0).get("stringCellType")); // 0

System.out.println(optionTable.get(1).get("defaultCellType"));// 1 <= Loaded as String
System.out.println(optionTable.get(1).get("stringCellType")); // 1
```

### Option：limit - Limit of number of rows to be loaded

<img width="260" alt="example_excel_option_2" src="https://user-images.githubusercontent.com/23234132/29819268-e40a802a-8cfa-11e7-8f56-ce8cf5df61e8.PNG">

```java
XlList limitedTable = bean.beans("limitedTable");
System.out.println(limitedTable.size());// 5 <= Number of rows loaded is limited to 5
System.out.println(limitedTable.get(0).string("value"));// 0.0 <= The list is started from row 1
System.out.println(limitedTable.get(1).string("value"));// 1.0
```

## Table to Sideway

Table grows to sideways can also be loaded.

<img width="563" alt="example_excel_tabletoright" src="https://user-images.githubusercontent.com/23234132/30060386-1b64ab26-927e-11e7-9743-eb2ff1b66410.png">

No difference on Java program.

# Definition Mode

By default, definition should be written in Row 1 and Column 1. This behavior can be changed by switching `DefinitionLoader` of `XlBeanReader`.

## "Comment" Definition Mode

Instead of using row 1 and column 1 for the definition, comment feature of Excel can be used.

<img width="544" alt="example_excel_comment" src="https://user-images.githubusercontent.com/23234132/30059718-41e2e266-927b-11e7-8cda-52b9da2c9c36.PNG">

```java
XlBeanReader reader = new XlBeanReaderBuilder()
    .definitionLoader(new ExcelCommentDefinitionLoader())
    .build();
InputStream in = XlBeanReaderTest.class.getResourceAsStream("TestBook_presidents_comment.xlsx");
XlBean bean = reader.read(in);
```

As shown in the above list, `ExcelCommentDefinitionLoader` should be set to `XlBeanReaderBuilder`.

Note） Symbol to validate the sheet is needed as a comment for R1C1.

## Options for Comment Definition Mode

Basically the same options for R1C1 definition mode can be used.

In addition to them, the below option is required specifically for this mode.

### Option：direction - Define table direction(for Comment definition mode only)

When table to sideways to be loaded, define option `?direction=right`.


