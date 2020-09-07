If you have a parameter that may or may not have a corresponding column in a spreadsheet, you can now tell ExcelToEnumerable to parse the parameter value if it's present, or just leave it as default if it's not.

## Example:

Imagine we have this class:

```csharp
public class OptionalPropertiesTestClass
{
    public string Name { get; set; }
    public decimal Fee1 { get; set; }
    public decimal Fee2 { get; set; }
    public decimal Fee3 { get; set; }
}
```

..and we want to map this class onto spreadsheets that:

* will always contain a 'Name' column
* may or may not contain 'Fee1', 'Fee2' or 'Fee3' columns
* could contain any number of other columns that we're happy to ignore

We could configure ExcelToEnumerable to read the spreadsheets like this:

```csharp
var results = "PATH/TO/MY/SPREADSHEET".ExcelToEnumerable<OptionalPropertiesTestClass>(x => x
    .IgnoreColumsWithoutMatchingProperties()
    .Property(y => y.Fee1).Optional()
    .Property(y => y.Fee2).Optional()
    .Property(y => y.Fee3).Optional()
);
```

## Make All Properties Optional by Default

In the above example, we could decide that we want to make _all_ of the properties optional by default, but make the `Name` property mandatory. We could achieve this with the following config:

```csharp
var results = "PATH/TO/MY/SPREADSHEET".ExcelToEnumerable<OptionalPropertiesTestClass>(x => x
    .IgnoreColumsWithoutMatchingProperties()
    .AllPropertiesOptionalByDefault()
    .Property(y => y.Name).Optional(false)
);
```