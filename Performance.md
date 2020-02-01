The chief reason for creating **ExcelToEnumerable** was to create a more performant Excel reader than that which was available in 2019. To ensure the library was at least as performant as other solutions we benchmarked against other free or open source libraries: [ExcelEntityMapper](https://github.com/TheHunter/ExcelEntityMapper), [ExcelNPOIStorage](https://www.nuget.org/packages/FileHelpers.ExcelNPOIStorage/) and [ExcelDataReader](https://github.com/ExcelDataReader/ExcelDataReader). 

We used [Benchmark Dot Net](https://benchmarkdotnet.org/) for our benchmarking tests and have included the benchmark project in the repo. The benchmark is to read 300 rows of spreadsheet data containing `int`s, `string`s and `DateTime`s

For comparison, here are the results from running the benchmark on a 2.7 GHz Quad-Core Intel Core i7 laptop in Windows 10:

| Package             | Operation |
|---------------------|----------:|
| *ExcelToEnumerable* | *30.86 ms*|
| ExcelEntityMapper   | 176.03 ms |
| ExcelNPOIStorage    | 212.79 ms |
| ExcelDataReader     | 239.45 ms |