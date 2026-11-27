# WeatherSphere 🌤️

WeatherSphere is an interactive weather web application built using
Blazor, C#, and ASP.NET Core. It provides real-time weather information,
five-day forecasts, and an interactive temperature simulator through
a modern and responsive user interface.

## Features

- **Interactive Dashboard:** Centralized navigation and feature overview.
- **Live Weather:** Retrieve current weather conditions for different cities.
- **Five-Day Forecast:** View minimum and maximum temperatures and weather conditions.
- **Temperature Simulator:** Increase, decrease, reset, and adjust temperature dynamically.
- **Temperature Conversion:** Automatic Celsius-to-Fahrenheit conversion.
- **Weather Classification:** Rule-based temperature classification and API-based weather conditions.
- **Weather Metrics:** Display humidity, wind speed, and temperature.
- **Error Handling:** Handle invalid city searches and API failures.
- **Responsive UI:** Modern cards, navigation sidebar, and adaptive layouts.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| C# | Application logic |
| Blazor | Interactive web components |
| ASP.NET Core | Web application framework |
| .NET 10 | Development framework |
| HTML5 | Page structure |
| CSS3 | Styling and responsive design |
| Bootstrap | UI components |
| Open-Meteo API | Real-time weather data |
| HttpClient | REST API integration |
| JSON | Data exchange |

## Project Structure

```text
BlazorApp1/
├── Components/
│   ├── Layout/
│   │   ├── MainLayout.razor
│   │   └── NavMenu.razor
│   ├── Pages/
│   │   ├── Home.razor
│   │   ├── Counter.razor
│   │   ├── Weather.razor
│   │   └── Error.razor
│   ├── App.razor
│   ├── Routes.razor
│   └── _Imports.razor
├── Properties/
├── wwwroot/
│   └── app.css
├── Program.cs
├── appsettings.json
├── BlazorApp1.csproj
└── README.md
```

## Application Workflow

1. The user enters a city name.
2. The Geocoding API retrieves its geographical coordinates.
3. The Weather API retrieves current weather and forecast data.
4. The JSON response is processed using C#.
5. Blazor dynamically renders the weather information.

## Getting Started

### Prerequisites

- .NET 10 SDK
- Visual Studio 2026 or a compatible IDE
- Internet connection for live weather data

### Installation

Clone the repository:

```bash
git clone https://github.com/priyanshh04/WeatherSphere.git
```

Navigate to the project directory:

```bash
cd WeatherSphere
```

Restore dependencies:

```bash
dotnet restore
```

Run the application:

```bash
dotnet run
```

Open the localhost URL displayed in the terminal.

Alternatively, open the project in Visual Studio and press `Ctrl + F5`.

## API Integration

WeatherSphere uses the following Open-Meteo APIs:

- [Weather Forecast API](https://open-meteo.com/en/docs)
- [Geocoding API](https://open-meteo.com/en/docs/geocoding-api)

No API key is required for supported non-commercial usage.

## Core Concepts Implemented

- Object-Oriented Programming (OOP)
- Component-Based Architecture
- Dependency Injection
- Asynchronous Programming
- REST API Integration
- JSON Parsing
- Event Handling
- Two-Way Data Binding
- Conditional Rendering
- State Management
- Exception Handling
- Responsive Web Design

## Future Enhancements

- Weather analytics and visualization
- Saved cities and favourite locations
- Database integration
- Dark and light mode
- Historical weather analysis
- Location-based weather detection
- Advanced weather alerts

## Author

**Priyansh Gangwar**

- [GitHub](https://github.com/priyanshh04)
- [LinkedIn](https://www.linkedin.com/in/priyansh-gangwar-955793307/)

---

Built using C#, Blazor, ASP.NET Core, and Open-Meteo.
