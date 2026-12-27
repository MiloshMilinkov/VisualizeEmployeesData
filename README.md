# Employee Hours · ASP.NET Core

A server-rendered report that totals hours by employee and flags anyone below **100 hours**. A separate chart service calculates each person’s share of the total.

![Illustrative report with 400 hours across three employees. The 80-hour row falls below the 100-hour threshold.](docs/hours-example.svg)

[Report view](Views/Employees/GetEmployeeNameAndTotalHourse.cshtml) · [Chart export](Services/EmployeeDataChartService.cs) · [Angular version](https://github.com/MiloshMilinkov/VisualizeEmployeesData_Angular)

## Read the report

The Razor table rounds totals to two decimal places. It highlights a row only when the unrounded total is below 100. An employee with exactly 100 hours stays unmarked.

The chart service first writes `EmployeeWorkHoursPieChart.svg`, then converts it to `EmployeeWorkHoursPieChart.png`. The [report page](Views/Employees/GetEmployeeNameAndTotalHourse.cshtml) itself displays the table.

## Local development

Run `dotnet run` from the repository root with the .NET 7 SDK. The report needs access to its configured time-entry source. Append this path to the address printed by ASP.NET Core.

```text
/Employees/GetEmployeeNameAndTotalHourse
```

The spelling of `Hourse` matches the controller action.

## How it was built

The [MVC controller](Controllers/EmployeesController.cs) asks the [employee service](Services/EmployeeService.cs) for totals and passes them to the view. OxyPlot draws the pie chart, and Skia converts the SVG to PNG.

[Development workflow](https://github.com/MiloshMilinkov/claude-workflow)
