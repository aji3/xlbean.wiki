# Access definition data

Sometimes you would want to access definition data.

For instance, in the excel sheet below,

<img width="583" alt="example_excel_single_item_1" src="https://user-images.githubusercontent.com/23234132/29818012-5a50272c-8cf5-11e7-8e79-98f05eee87c6.PNG">


Logically definition data should look like this:

```java
definitions = [
  {
    "name" = "presidents",
    "attributes" = [
      {
        "name": "name",
        "cell": {
          "column": 2
        }
      }, {
        "name": "dateOfBirth",
        "cell": {
          "column": 3
        }
      }, {
        "name": "stateOfBirth",
        "cell": {
          "column": 4
        }
      }, {
        "name": "inOfficeFrom",
        "cell": {
          "column": 5
        }
      }, {
        "name": "inOfficeTo",
        "cell": {
          "column": 6
        }
      }, {
        "name": "numberOfDaysInOffice",
        "cell": {
          "column": 7
        }
      }, {
        "name": "~",
        "cell": {
          "row": 7
        }
      }
    ]
  }, {
    "name": "name",
    "cell": {
      "row": 2,
      "column": 3
    }
  }, {
    "name": "stats.totalArea",
    "cell": {
      "row": 3,
      "column": 3
    }
  }, {
    "name": "stats.gdp",
    "cell": {
      "row": 4,
      "column": 3
    }
  }
]
```

You can access this information by using org.xlbean.XlBeanReader#readContext

```
InputStream in = new FileInputStream("example/presidents.xlsx");
XlBeanReader reader = new XlBeanReader();
XlBeanReaderContext context = reader.readContext(in);

Map<String, Definition> definitionMap = context.getDefinitions().toMap();
System.out.println(definitionMap.get("name")); // SingleDefinition [name=name, cell=XlCellAddress [row=2, column=3], options={}]
System.out.println(((TableDefinition) definitionMap.get("presidents")).getAttributes().get("name")); // SingleDefinition [name=name, cell=XlCellAddress [row=null, column=2], options={}]
System.out.println(((TableDefinition) definitionMap.get("presidents")).getAttributes().get("dateOfBirth")); // SingleDefinition [name=dateOfBirth, cell=XlCellAddress [row=null, column=3], options={}]
System.out.println(((TableDefinition) definitionMap.get("presidents")).getAttributes().get("stateOfBirth")); // SingleDefinition [name=stateOfBirth, cell=XlCellAddress [row=null, column=4], options={}]

// of course, XlBean can be obtained from the context as well
XlBean xlbean = context.getXlBean();
```


