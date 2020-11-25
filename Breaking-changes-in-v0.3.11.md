* By default, ExcelToEnumerable will ignore columns without matching properties, and properties without matching columns, rather than throw an exception. To ensure every column has a matching property, use `.IgnoreColumnsWithoutMatchingProperties(false)`. To ensure every property has a matching column, use `.IgnorePropertiesWithoutMatchingColumns(false)`.
* `AllPropertiesOptionalByDefault` has been renamed `IgnorePropertiesWithoutMatchingColumns`
* `IExcelToEnumerableOptions -> UniqueFields` has been renamed `UniqueProperties`
* The typo in `IExcelToEnumerableOptions -> OnReadingerHeaderRowAction` has been corrected to `OnReadingHeaderRowAction`
* `IExcelToEnumerableOptions -> SkippedFields` has been renamed `UnmappedProperties`
* `IExcelToEnumerableOptions -> RowNumberColumn` has been renamed `RowNumberProperty`
* `IExcelToEnumerableOptions -> LoweredRowNumberField` has been renamed `LoweredRowNumberProperty`
* `IExcelToEnumerableOptions -> OptionalFields` has been renamed `OptionalProperties`
* `IExcelToEnumerableOptions -> ExplicitlyRequiredFields` has been renamed `ExplicitlyRequiredProperties`