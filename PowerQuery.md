# Running total for grouped rows

## Requirements
- group rows by one or more columns
- within groups calculate running total
- exclude rows over the threshold
- initial data table

|UserID|Date|Value|
|--|--|--|
|2254|26.10.2023|100|
|2270|26.10.2023|0|
|2270|26.10.2023|100|
|2270|27.10.2023|100|
|2301|26.10.2023|50|
|2301|26.10.2023|30|
|2301|26.10.2023|70|
|2301|27.10.2023|70|
|2301|27.10.2023|100|

## Solution #1

- group, add index and sort from the largest value down

```
Group = Table.Group(
  Source,
  {"UserID", "Date"},
  {
    {
	  "Group",
	  each Table.AddIndexColumn(
	    Table.Sort(
		  _,
		  {"Value", Order.Descending}
		),
		"Index",
		0,
		1
	  )
	}
  }
)
```

- calculate running total within group with function and selecting rows filtered by index

```
Totals = Table.TransformColumns(
  Group,
  {
    {
	  "Group",
	  each Table.AddColumn(
	    _,
		"RunningTotal",
		(i) => List.Sum(
		  Table.SelectRows(
		    _,
			each [Index] <= i[Index]
		  )[Value]
		)
	  )
	}
  }
)
```

## Solution #2

- group, and sort from the largers workload down

```
Group = Table.Group(
  Source,
  {"UserID", "Date"},
  {
    {
	  "Grouped",
	  each Table.Sort(
	    _,
		{"Value",Order.Descending}
	  )
	}
  }
)
```

- calculate running total within group with List.Generate function and iteration loop

```
Totals = Table.TransformColumns(
	Group,
	{
		"Grouped",
		each Table.FromRecords(
			List.Generate(
				() => [
					total = Table.Column(_,"Value"){0},
					i = 0,
					max = List.Count(Table.Column(_,"Value")),
					all = _,
					rec = _{0}
				],
				each [i] < [max],
				each [
					total = [total] + [all]{[i]+1}[Value],
					i = [i] + 1,
					max = [max],
					all=[all],
					rec = [all]{[i]+1}
				],
				each [[total]] & [rec]
			)
		)
	}
)

```

## References
- [RunningTotals.xlsx](https://github.com/najt-blek/reference-knowledge/files/13216089/RunningTotals.xlsx)
- [Create Running Totals in Power Query M (Ultimate Guide) | BI Gorilla](https://gorilla.bi/power-query/running-total/)
