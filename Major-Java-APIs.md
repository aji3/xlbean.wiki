# Read

## Read XlBean only

* XlBean read(InputStream)
* XlBean read(File)

```
InputStream in = XlBeanReaderTest.class.getResourceAsStream("TestBook_format.xlsx");

XlBeanReader reader = new XlBeanReader();
XlBean bean = reader.read(in);
```

## Read XlBean and Definitions

* XlBeanReaderContext readContext(InputStream)
* XlBeanReaderContext readContext(File)

```
InputStream in = XlBeanReaderTest.class.getResourceAsStream("TestBook_option.xlsx");

XlBeanReader reader = new XlBeanReader();
XlBeanReaderContext context = reader.readContext(in);
XlBean bean = context.getXlBean();
DefinitionRepository definitions = context.getDefinitions();
```

# Get values from XlBean

