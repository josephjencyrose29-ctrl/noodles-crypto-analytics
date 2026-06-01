# DAX Measures Syntax Reference

```DAX
Total Engagements =
SUM(vw_executivedashboard[TotalEngagements])
```

```DAX
Avg Engagement Score =
AVERAGE(vw_executivedashboard[AvgEngagementScore])
```

```DAX
Total Likes =
SUM(vw_executivedashboard[TotalLikes])
```

```DAX
Total Comments =
SUM(vw_executivedashboard[TotalComments])
```

```DAX
Total Retweets =
SUM(vw_executivedashboard[TotalRetweets])
```

```DAX
Active Tokens =
DISTINCTCOUNT(vw_executivedashboard[CurrencySymbol])
```

```DAX
Total Engagements (Time) =
SUM(vw_timeseries[TotalPosts])
```

```DAX
Engagements Previous Day =
CALCULATE(
    [Total Engagements (Time)],
    DATEADD(DimDate[FullDate], -1, DAY)
)
```

```DAX
Engagement Growth % =
DIVIDE(
    [Total Engagements (Time)] - [Engagements Previous Day],
    [Engagements Previous Day],
    0
) * 100
```

```DAX
Engagements 7D Avg =
CALCULATE(
    [Total Engagements (Time)],
    DATESINPERIOD(
        DimDate[FullDate],
        MAX(DimDate[FullDate]),
        -7,
        DAY
    )
) / 7
```

```DAX
Engagements 30D Avg =
CALCULATE(
    [Total Engagements (Time)],
    DATESINPERIOD(
        DimDate[FullDate],
        MAX(DimDate[FullDate]),
        -30,
        DAY
    )
) / 30
```

```DAX
Engagement Rank =
RANKX(
    ALL(vw_executivedashboard[CurrencySymbol]),
    [Total Engagements],
    ,
    DESC
)
```

```DAX
Token Engagement Rank =
RANKX(
    ALL(vw_executivedashboard[CurrencySymbol]),
    [Total Engagements],
    ,
    DESC,
    Dense
)
```

```DAX
Platform Total Engagements =
SUM(vw_socialanalytics[TotalEngagements])
```

```DAX
Platform Avg Engagement Score =
AVERAGE(vw_socialanalytics[AvgEngagementScore])
```

```DAX
Last Engagement Date =
MAX(vw_socialanalytics[LastEngagement])
```

```DAX
Platform Engagement Share % =
DIVIDE(
    [Platform Total Engagements],
    CALCULATE(
        [Platform Total Engagements],
        ALL(vw_socialanalytics[PlatformName])
    ),
    0
)
```

```DAX
Engagement Share % =
DIVIDE(
    [Total Engagements],
    CALCULATE(
        [Total Engagements],
        ALL(vw_executivedashboard)
    ),
    0
) * 100
```

```DAX
Engagement Quality =
SWITCH(
    TRUE(),
    [Avg Engagement Score] >= 0.8, "Excellent",
    [Avg Engagement Score] >= 0.6, "Good",
    [Avg Engagement Score] >= 0.4, "Average",
    "Low"
)
```

```DAX
High Engagement Flag =
IF([Total Engagements] >= 10000, 1, 0)
```
