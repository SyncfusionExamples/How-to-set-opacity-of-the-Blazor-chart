# How to set opacity in a Syncfusion Blazor Chart

## Overview

This sample demonstrates how to customize the transparency of a chart series in Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts). The implementation renders a `SplineArea` series using the `SfChart` component and applies transparency through the [`ChartSeries.Opacity`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartSeries.html#Syncfusion_Blazor_Charts_ChartSeries_Opacity) property.

The sample binds a strongly typed collection of country-based data to the chart and displays the series using a semi-transparent green fill. Adjusting series opacity is useful when visualizing overlapping chart elements, improving readability, and highlighting important data without completely obscuring underlying chart content.

## Features

- **Series opacity customization** - Demonstrates how to adjust the opacity of chart series to control their visual appearance.
- **Transparent data visualization** - Applies transparency effects to chart elements for improved visual presentation.
- **Multiple series comparison** - Enhances the visibility of overlapping series by using opacity settings to distinguish data sets.
- **Improved data focus** - Highlights important data while reducing the visual prominence of secondary information.
- **Customizable appearance** - Allows opacity values to be configured based on specific design and reporting requirements.
- **Enhanced Chart readability** - Improves the interpretation of densely populated charts through controlled transparency effects.
- **Interactive visualization support** - Combines opacity settings with chart features such as tooltips, legends, and data labels.
- **Flexible styling options** - Demonstrates how chart aesthetics can be tailored without modifying the underlying data.
- **Syncfusion Chart integration** - Showcases the appearance customization capabilities of the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`ChartOpacity.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `ChartOpacity.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart Title="Olympic Medals">

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@MedalDetails" XName="X" YName="Y" Opacity="0.5" Fill="Green" Type="ChartSeriesType.SplineArea">
            <ChartSeriesBorder Width="2" Color="black"></ChartSeriesBorder>
        </ChartSeries>
    </ChartSeriesCollection>
    
</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double Y { get; set; }
    }

    public List<ChartData> MedalDetails = new List<ChartData>
    {
        new ChartData { X= "South Korea", Y= 39.4 },
        new ChartData { X= "India", Y= 61.3 },
        new ChartData { X= "Pakistan", Y= 20.4 },
        new ChartData { X= "Germany", Y= 65.1 },
        new ChartData { X= "Australia", Y= 15.8 },
        new ChartData { X= "Italy", Y= 29.2 },
        new ChartData { X= "United Kingdom", Y= 44.6 },
        new ChartData { X= "Saudi Arabia", Y= 9.7 },
        new ChartData { X= "Russia", Y= 40.8 },
        new ChartData { X= "Mexico", Y= 31 },
        new ChartData { X= "Brazil", Y= 75.9 },
        new ChartData { X= "China", Y= 51.4 }
    };
}

```

The following screenshot illustrate the output of the above code snippet.

**Output:**

![](/opacity.png)

## References

* **Documentation**: https://help.syncfusion.com/chart-sdk/blazor/charts/chart-types/spline-area#series-customization

* **Online example**: https://blazor.syncfusion.com/demos/chart/spline-area?theme=fluent2