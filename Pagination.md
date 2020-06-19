Simplifies pagination. The are several levels of pagination are supported:

1. `TotalCountList<T>`. The developer constructs the target source manually and should provide a total count of records. If not provided it will be evaluated.
2. `OffsetLimitList<T>`. The developer provides base source and the subset source will be calculated for him based on offset and limit parameters. Total records count will be evaluated as well if not provided.
3. `PagedList<T>`. The developer provides base source and subset source will be calculated for him based on-page and page size parameters. Total records count will be evaluated as well if not provided.

![](https://github.com/Saritasa/SaritasaTools/blob/master/docs/common/pagination.png)
