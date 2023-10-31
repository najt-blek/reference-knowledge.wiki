# Running total for grouped rows

- group rows by one or more columns
- within groups calculate running total
- exclude rows over the threshold

## Solution
- initial data table

|UserId|Date|Workload|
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

- group, add index and sort from the largers workload down

```
= Table.Group(
  Source,
  {"UserId", "Date"},
  {
    {
	  "Group",
	  each Table.AddIndexColumn(
	    Table.Sort(
		  _,
		  {"Workload", Order.Descending}
		),
		"Index",
		0,
		1
	  )
	}
  }
)
```

- calculate running total within group

```
Total = Table.TransformColumns(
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