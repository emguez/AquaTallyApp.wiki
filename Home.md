Quick Test (Easiest Way)

Download Java 17+

Temurin (Adoptium) → Choose Java 17 or newer.

Check install:

java -version


Download the App

Get the prebuilt file: AquaTallyApp-all.jar from the Releases page.

Run the App

macOS / Linux:

java -jar AquaTallyApp-all.jar


Windows (PowerShell or Command Prompt):

java -jar AquaTallyApp-all.jar


Weather Feature

A temporary OpenWeather key is included so the weather should work immediately.

If it doesn’t, create a file:

macOS/Linux: ~/.aquatally/config.properties

Windows: %USERPROFILE%\.aquatally\config.properties

openweather.apiKey=YOUR_API_KEY
weather.city=Toronto
weather.units=imperial