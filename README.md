# Live Weather Scene

A Unity scene (C#) whose sky, sunlight and on-screen info change to match the live weather in five cities. Solo project, Nov 2026, made as coursework at UCF.

- **Watch it:** [demo.mp4](demo.mp4)

This repo holds only the scripts I wrote and a demo video. It isn't the full Unity project, and it doesn't include an API key.

## Where to look

| File | What it shows |
|---|---|
| [WeatherManager.cs](Scripts/Weather/WeatherManager.cs) | Calls the OpenWeatherMap REST API and reports network and response errors separately. |
| [WeatherController.cs](Scripts/Weather/WeatherController.cs) | Parses the JSON and announces new weather through an event. Ignores a late response if the user has already picked another city. |
| [SceneWeatherApplier.cs](Scripts/Weather/SceneWeatherApplier.cs) | Turns the weather code, temperature, sunrise and sunset into a sky and sun position. |
| [WebImageManager.cs](Scripts/Images/WebImageManager.cs) | Downloads each web image once. If several billboards ask for it at the same time, they share that download. |
| [PlayFabAnalytics.cs](Scripts/Analytics/PlayFabAnalytics.cs) | Sends an analytics event each time a city's weather loads. Holds the event if login hasn't finished. |
| [WeatherControllerEditor.cs](Scripts/Editor/WeatherControllerEditor.cs) | Adds a city switcher to the Unity Inspector. |

## Credits

Weather data: [OpenWeatherMap](https://openweathermap.org). Skyboxes: Fantasy Skybox FREE (Unity Asset Store). Billboard images: NASA, The Metropolitan Museum of Art and the Art Institute of Chicago.
