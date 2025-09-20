"# OpenWeather API Documentation" 

This project explains about Openweather API documentation which includes:
-Quickstart guide
-Authentication
-EndPoints
-Request & Response
-Error Handling





## Quickstart
To quickly test the API, run the following command in your terminal (replace `YOUR_API_KEY` with your actual API key):

```bash
curl "https://api.openweathermap.org/data/2.5/weather?q=Hyderabad&appid=YOUR_API_KEY" #units=metric for celsius temperature
#709b315c72e30521a1b63a84c7cf0c0a

```

## Authentication

We require an API key for all requests

**Steps to get an API key:**
1.Sign up at  [OpenWeather](https://openweathermap.org/api)
2.Click on "API" section above
3.Copy  your "API KEY" 

**Usage Example**
`curl "https://api.openweathermap.org/data/2.5/weather?q=London&appid=709b315c72e30521a1b63a84c7cf0c0a" `


## EndPoints
 
They are just URLs you call to get data from the API

### 1.Current Weather Data
-**Endpoint:** /weather
-**Method:** GET
-**Parameters:**
    -`q` ->City Name(required)
    -`units` ->metric or imperial(optional) #celsius for metric and  Fahrenheit for imperial 
    -`appid` ->Your API key(required)

**Example Request:**
```bash
curl "https://api.openweathermap.org/data/2.5/weather?q=London&units=metric&appid=YOUR_API_KEY"
```

### 2. Air Pollution Data
- **Endpoint:** /air_pollution
- **Method:** GET
- **Parameters:**
  - lat → Latitude (required)
  - lon → Longitude (required)
  - appid → Your API key (required)

**Example Request:**
```bash
curl "https://api.openweathermap.org/data/2.5/air_pollution?lat=35&lon=139&appid=YOUR_API_KEY"
```


## Request & Response

### Example Response
```json
{
  "coord": { "lon": 78.4744, "lat": 17.3753 },
  "weather": [
    { "id": 721, "main": "Haze", "description": "haze", "icon": "50n" },
    { "id": 500, "main": "Rain", "description": "light rain", "icon": "10n" }
  ],
  "base": "stations",
  "main": {
    "temp": 29.5,
    "humidity": 62,
    "pressure": 1010
  },
  "name": "Hyderabad"
}
```

### Current Weather
```json
{
  "coord": { "lon": 78.4744, "lat": 17.3753 },
  "weather": [{ "description": "haze" }],
  "main": { "temp": 29.5, "humidity": 62, "pressure": 1010 },
  "name": "Hyderabad"
}
```

## Error Handling

```markdown
### Error handling 

| HTTP Status | Meaning           | ExampleReason             |
|------------|-----------------|----------------------------|
| 200        | Success          | Valid request              |
| 401        | Unauthorized     | Missing or invalid API key |
| 404        | Not Found        | City name not found        |
| 429        | Too Many Requests| Rate limit exceeded        |
```