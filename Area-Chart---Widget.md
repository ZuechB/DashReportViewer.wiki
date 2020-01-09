### <a href="https://github.com/ZuechB/DashReportViewer/wiki/Widgets"><- Go Back</a>

<code>
    var widgets = new List<Widget>();
    var dataPoints = new List<AreaChartDataPoint>();

    dataPoints.Add(new AreaChartDataPoint()
    {
        Label = "Sales",
        Data = new List<int>() { 1000, 400, 400, 200 }
    });

    dataPoints.Add(new AreaChartDataPoint()
    {
        Label = "Expenses",
        Data = new List<int>() { 1170, 460, 1000, 3000 }
    });

    widgets.Add(new Widget(widgetName)
    {
        Content = new AreaChartContent()
        {
            dataPoints = dataPoints,
            XAxis = new List<string>() { "Year", "2013", "2014", "2015", "2016"}
        },
        Column = 6
    });

    return widgets;
</code>