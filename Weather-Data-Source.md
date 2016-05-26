### SITE:
http://openweathermap.org/api

### OwmWeatherService.java:

    @Override
    public WeatherObservation getWeather(double latitude, double longitude) {
        try {
            String query = "lat=" + latitude + "&lon=" + longitude + "&units=metric";
            if (mLanguageCode != null) {
                query += "&lang=" + mLanguageCode;
            }
            if (mApiKey != null) {
                query += "&APPID=" + mApiKey;
            }
            URI uri = new URI("http", "api.openweathermap.org", "/data/2.5/weather", query, null);
            URL url = new URL(uri.toASCIIString());
            HttpURLConnection conn = (HttpURLConnection) url.openConnection();
            try {
                if (conn.getResponseCode() == HttpURLConnection.HTTP_OK) {
                    InputStream in = new BufferedInputStream(conn.getInputStream());
                    return readStream(in);
                }
            } finally {
                conn.disconnect();
            }
        } catch (URISyntaxException e) {
            Log.wtf(TAG, "Invalid URI", e);
        } catch (MalformedURLException e) {
            Log.wtf(TAG, "Invalid URL", e);
        } catch (IOException e) {
            Log.e(TAG, "Failed to retrieve weather data", e);
            return null;
        }
        return null;
    }