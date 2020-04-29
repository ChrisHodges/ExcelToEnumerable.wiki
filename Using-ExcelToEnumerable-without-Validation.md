ExcelToEnumerable's validation features are pretty extensive, but there may be times you'd rather just read the spreadsheet data into memory, and validate it later using some other mechanism. If that sounds like your use case, this quick guide will help you pull in your data with minimal fuss.

Imagine you've got a spreadsheet of store opening times that looks something like this:

|   |    A     |  B                  | C                    | D                 | E                |
|---|----------|---------------------|----------------------|-------------------|------------------|
| 1
| 2 | **Store**| **Area**            | **Mon-Fri Opening Times**| **Sat Opening Times** | **Sun Opening Times** |
| 3 | London.  | London & South East | 8am-5pm              | 9am-5pm           | Closed           |
| 4 | Brighton | London & South East | 8:30 - 5:30          | 9:00 - 17:30      | 9:00 - 13:00     |
| 5 | York     | Yorkshire           |  9am - 5:30pm        | 9am - 4am         | Closed           |

You decide to import the data using **ExcelToEnumerable**, and then do the tricky timespan validation afterwards in memory. In that case, create a class where all the properties are strings representing the unvalidated columns of the spreadsheet e.g:

```csharp
public class SpreadsheetRow
{
	public string Store {get;set;}
	public string Area {get;set;}
	public string MonFriTimes {get;set;}
	public string SatTimes {get;set;}
	public string SunTimes {get;set;}
}
```

You'll need to decide if you want to map properties to columns by header name or column letter. For this example, let's go with column letters. Your ExcelToEnumerable configuration will look like:

```csharp
var spreadsheetData = spreadsheetStream.ExcelToEnumerable<SpreadsheetRow>(o => o
	.UsingHeaderNames(false) // - We're mapping by column letter in this example
	.StartingFromRow(3) // - The data in this example starts on the 3rd row
	.Property(c => c.Store).UsesColumnLetter("A")
	.Property(c => c.Area).UsesColumnLetter("B")
	.Property(c => c.MonFriTimes).UsesColumnLetter("C")
	.Property(c => c.SatTimes).UsesColumnLetter("D")
	.Property(c => c.SunTimes).UsesColumnLetter("E"));
```

That's nearly all you need, but what if you find an error on one of the rows and you want to report the row number to the user? The `MapsToRowNumber()` config option will help you do this. Let's add a `RowNumber` integer property to our `SpreadsheetRow` class:

```csharp
public class SpreadsheetRow
{
	public string Store {get;set;}
	public string Area {get;set;}
	public string MonFriTimes {get;set;}
	public string SatTimes {get;set;}
	public string SunTimes {get;set;}
	
	public int RowNumber {get;set;}
}
```

and map it to the row number in our config:

```csharp
var spreadsheetData = spreadsheetStream.ExcelToEnumerable<SpreadsheetRow>(o => o
    .UsingHeaderNames(false)
    .StartingFromRow(3)
    .Property(c => c.Store).UsesColumnLetter("A")
    .Property(c => c.Area).UsesColumnLetter("B")
    .Property(c => c.MonFriTimes).UsesColumnLetter("C")
    .Property(c => c.SatTimes).UsesColumnLetter("D")
    .Property(c => c.SunTimes).UsesColumnLetter("E")
    
    .Property(c => c.RowNumber).MapsToRowNumber());
```

And that's all you need to read the spreadsheet into memory.

One final thing to remember - if you're using `.UsingHeaderNames(false)` because you're mapping properties to columns by column name/number then you'll need to explicitly map all of the properties in your class to a column, or ignore them using:

`.Property(c => c.MyProperty).Ignore()`