# Optional parameters

If you have a parameter that may or may not have a corresponding column in a spreadsheet, you can now tell ExcelToEnumerable to parse the parameter value if it's present, or just leave it as default if it's not.

## Example:

Imagine we have this class:

```
public class OptionalParametersTestClass
    {
        public string Name { get; set; }
        public decimal Fee1 { get; set; }
        public decimal Fee2 { get; set; }
        public decimal Fee3 { get; set; }
    }
```csharp

And we want to map this class onto spreadsheets that:

* Will always contain a 'Name' column
* May or may not contain 'Fee1', 'Fee2' or 'Fee3' columns
* Could contain any number of other columns that we're happy to ignore

We could configure ExcelToEnumerable to read the spreadsheets like this:

```csharp
var results = "PATH/TO/MY/SPREADSHEET".ExcelToEnumerable<OptionalParametersTestClass>(x => x
                .IgnoreColumsWithoutMatchingProperties()
                .Property(y => y.Fee1).Optional()
                .Property(y => y.Fee2).Optional()
                .Property(y => y.Fee3).Optional()
            );
```