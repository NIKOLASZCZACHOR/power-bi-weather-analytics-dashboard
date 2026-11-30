# Weather Analytics Dashboard

## 1. Project Overview

An interactive Power BI dashboard built using WeatherAPI data to monitor current weather conditions, air quality metrics, and weather forecasts across multiple European cities.

The project demonstrates a complete Business Intelligence workflow, including:

- REST API integration
- Power Query data transformation
- Data modeling
- DAX calculations
- Conditional formatting
- Interactive dashboard design
- Multi-theme user experience

The dashboard combines current weather information, air quality analysis, and forecast insights within a modern and interactive interface.

## 2. Dashboard Preview

The dashboard supports three visual themes connected through page navigation, enhancing the user experience while demonstrating interface customization within Power BI.

### Arctic Blue Theme

![Arctic Blue Theme](images/dashboard-arctic-blue.png)

### Aurora Sunset Theme

![Aurora Sunset Theme](images/dashboard-aurora-sunset.png)

### Purple Night Theme

![Purple Night Theme](images/dashboard-purple-night.png)

## 3. Data Model

The report uses a dimensional data model designed to support the analysis of current weather conditions, air quality metrics, and forecast data across multiple locations.

### Model View

![Power BI data model](images/data-model.png)

The model follows a star-schema-inspired approach, with the `Locations` table acting as the central location dimension and connecting the current weather and forecast datasets.

This structure improves model readability, reduces unnecessary data duplication, and enables consistent filtering across report visuals.

### Model Structure

The model consists of:

- **`Locations`** – dimension table containing unique location names and serving as the central lookup table.
- **`Current`** – table containing current weather conditions and air quality measurements.
- **`Forcast_Day`** – table containing daily weather forecast data.
- **`Forcast_Hour`** – table containing hourly weather forecast records.
- **`_Measures`** – dedicated table used to organize DAX measures and report business logic.

### Relationships

The `Locations` table provides a common location context for the current weather and forecast data.

It is connected to the weather tables through relationships that allow location filters to propagate across current conditions, daily forecasts, and hourly forecasts.

This structure supports consistent data aggregation across report visuals while keeping the model organized and reducing unnecessary duplication.

### DAX Measures

A dedicated `_Measures` table is used to centralize calculated measures and business logic.

Customed to:

- Generate dynamic weather KPIs.
- Classify air quality levels based on pollutant thresholds.
- Display contextual recommendation messages.
- Apply conditional formatting and color coding.
- Calculate chart scaling and visual indicators.
- Dynamically display temperatures, wind speed, and update timestamps.

Separating DAX measures into the `_Measures` table improves model organization, readability, and report maintenance.

## 4. Data Source & Power Query

Weather and air quality data were retrieved from the WeatherAPI REST API using Power Query.

The API returns JSON responses containing current weather conditions, air quality measurements, hourly forecasts, and daily forecasts for multiple European cities.

### ETL Process

Power Query was used as the ETL layer to:

- Connect to the WeatherAPI REST API.
- Retrieve and parse JSON responses.
- Expand nested records and lists.
- Transform and clean the source data.
- Combine data retrieved for multiple locations.
- Create structured datasets for current conditions, hourly forecasts, and daily forecasts.
- Load the transformed data into the Power BI semantic model.

This process converts the nested API responses into structured datasets that can be used by the data model, DAX measures, and report visuals.

### API Connection

![Power Query API connection](images/power-query-api-connection.png)

*Power Query connection to the WeatherAPI REST API. The API credential has been hidden in the screenshot for security purposes.*

### Data Flow

The overall data flow can be summarized as:

**WeatherAPI → JSON response → Power Query transformations → Power BI semantic model → DAX → Dashboard visuals**

## 5. DAX Business Logic

Custom DAX measures were created to transform raw weather and air quality measurements into dynamic KPIs, classifications, recommendations, and visual indicators used throughout the dashboard.

### 5.1 Air Quality Classification

The dashboard uses custom DAX logic to classify air quality based on the PM10 concentration available in the `Current` table.

> **Note:** The classification shown in the dashboard is based directly on PM10 concentration thresholds. The variable name `AQI` is used internally in the DAX measure, but the measure does not calculate an official standardized Air Quality Index (AQI).

#### Dashboard Output

![Air quality overview](images/air-quality-overview.png)

### PM10 Status

The following measure converts the selected PM10 measurement into a user-friendly air quality category:

```DAX
AQI Status Text =
VAR AQI =
    ROUND(
        SELECTEDVALUE('Current'[current.air_quality.pm10]),
        0
    )

RETURN
    SWITCH(
        TRUE(),
        AQI <= 50, "Good",
        AQI <= 100, "Moderate",
        AQI <= 150, "Unhealthy for Sensitive",
        AQI <= 200, "Unhealthy",
        AQI <= 300, "Very Unhealthy",
        "Hazardous"
    )
```

This measure allows the dashboard to translate a raw PM10 value into a category that can be displayed directly in the air quality visual.

#### Example: Moderate Classification

![PM10 moderate classification](images/pm10-classification-moderate.png)

#### Example: Good Classification

![PM10 good classification](images/pm10-classification-good.png)

### 5.2 Contextual Air Quality Recommendation

A second DAX measure uses the selected PM10 concentration to return a contextual recommendation:

```DAX
AQI Suggestion =
VAR AQI =
    SELECTEDVALUE('Current'[current.air_quality.pm10])

RETURN
    SWITCH(
        TRUE(),
        AQI <= 50, "Excellent air quality. Outdoor activities are safe.",
        AQI <= 100, "Air quality is acceptable for most people.",
        AQI <= 150, "Sensitive individuals should limit prolonged outdoor exposure.",
        AQI <= 200, "Reduce outdoor physical activity when possible.",
        AQI <= 300, "Avoid prolonged outdoor activities.",
        "Remain indoors whenever possible and use protective respiratory equipment outdoors."
    )
```

The returned text changes dynamically with the selected location and its current PM10 measurement.

### 5.3 Conditional Formatting

The dashboard also uses DAX measures to assign colors dynamically based on pollutant concentration thresholds.

#### PM10 Color Logic

```DAX
PM10 Color =
VAR AQI =
    ROUND(
        SELECTEDVALUE('Current'[current.air_quality.pm10]),
        0
    )

RETURN
    SWITCH(
        TRUE(),
        AQI <= 50, "#43d946",
        AQI <= 100, "#fff570",
        AQI <= 200, "#ff9800",
        AQI <= 300, "#d99343",
        AQI <= 400, "#ff5b0f",
        "#d95243"
    )
```

This measure dynamically assigns a color to the PM10 indicator, allowing users to distinguish different concentration levels visually without relying only on the numeric value.

#### Conditional Formatting Output

![Pollutant conditional formatting](images/pollutant-conditional-formatting.png)

The same DAX-based conditional formatting approach was applied to multiple air quality indicators, including:

- PM10
- PM2.5
- CO
- NO2
- SO2
- O3

This creates a consistent visual language across the air quality section of the dashboard.

### 5.4 Dynamic KPI Calculations

DAX was also used to support custom visual indicators and progress-style elements.

For example, the following measure calculates the remaining portion of the daily rain probability:

```DAX
left_value_rain =
100 -
SUM(
    Forcast_Day[forecast.forecastday.day.daily_chance_of_rain]
)
```

The result complements the daily chance of rain value so that the two components can be used together in precipitation probability gauges and progress indicators.

![Rain probability visual](images/rain-probability-visual.png)

## 6. Key Features

- Current weather and air quality monitoring
- WeatherAPI REST API integration
- JSON data retrieval and transformation
- Power Query ETL process
- Dimensional, star-schema-inspired data model
- Dynamic DAX calculations
- PM10-based air quality classification
- Contextual air quality recommendations
- Conditional formatting based on pollutant thresholds
- Interactive KPI cards and visual indicators
- Daily and hourly forecast visualizations
- Multi-theme dashboard design
- Page navigation between visual themes
- Custom user interface designed in Figma

## 7. Tools & Technologies

- **Power BI** – data modeling, DAX calculations, report development, and visualization
- **Power Query** – API connection, ETL, JSON parsing, and data transformation
- **DAX** – dynamic KPIs, classifications, recommendations, and conditional formatting
- **WeatherAPI** – source of weather, forecast, and air quality data
- **REST API** – external data integration
- **JSON** – source data format returned by the API
- **Figma** – custom dashboard interface and visual theme design
- **GitHub** – project documentation and repository hosting

## 8. Security & API Configuration

The dashboard retrieves weather and air quality data from WeatherAPI through a REST API connection configured in Power Query.

For security reasons, the original API credentials have been removed from all public `.pbix` files and replaced with the placeholder:

`YOUR_API_KEY`

The included Power BI files preserve previously retrieved weather data as historical snapshots, allowing the dashboard, filters, location selection, and theme navigation to be explored without exposing private API credentials.

To refresh the data, users must:

1. Obtain their own API key from WeatherAPI.
2. Open the `.pbix` file in Power BI Desktop.
3. Open **Transform data** to access Power Query.
4. Replace `YOUR_API_KEY` in the city source queries with their own WeatherAPI key.
5. Apply the changes and refresh the data.

> **Security Note:** The original WeatherAPI key is not included in the public project files.

## 9. Repository Structure

The repository is organized as follows:

```text
power-bi-weather-analytics-dashboard/
│
├── power-bi-files/
│   ├── Weather_Analytics_Dashboard_Public_2026-10-04.pbix
│   ├── Weather_Analytics_Dashboard_Public_2026-10-08.pbix
│   ├── Weather_Analytics_Dashboard_Public_2026-10-20.pbix
│   └── Weather_Analytics_Dashboard_Public_2026-10-31.pbix
│
├── images/
│   ├── dashboard-arctic-blue.png
│   ├── dashboard-aurora-sunset.png
│   ├── dashboard-purple-night.png
│   ├── data-model.png
│   ├── power-query-api-connection.png
│   ├── air-quality-overview.png
│   ├── pm10-classification-moderate.png
│   ├── pm10-classification-good.png
│   ├── pollutant-conditional-formatting.png
│   └── rain-probability-visual.png
│
└── README.md
  ```

### Power BI Files

The `power-bi-files` directory contains four public Power BI snapshots refreshed on different dates:

- **October 4, 2026**
- **October 8, 2026**
- **October 20, 2026**
- **October 31, 2026**

Each `.pbix` file preserves the weather and air quality data available at the time of its respective refresh. Together, the snapshots demonstrate the dashboard working with API data retrieved at different points in time.

The `images` directory contains dashboard previews and screenshots used throughout the technical documentation.
