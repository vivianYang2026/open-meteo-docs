---
slug: /
---

# Quickstart with the Open-Meteo Forecast API
Open-Meteo Forecast API is a service that returns current weather conditions and forecasts for any location on Earth.

## Prerequisites
* A terminal with curl installed.
* No API key is required.

## Using the Open-Meteo Forecast API
1. Make a weather request using `curl`, followed by the endpoint URL. Use `?` to specify the parameters. For more information, refer to [the Open-Meteo API documentation](https://open-meteo.com/en/docs#api_documentation).

    This example makes a request to get the current temperature in Taipei.
   
    ```bash
    curl "https://api.open-meteo.com/v1/forecast?latitude=25.03&longitude=121.56&current=temperature_2m"
    ```

    :::note
    On Windows PowerShell, enter the full program name `curl.exe` instead of `curl` in every command in this guide.
    :::

2. The response is in JSON format and appears on a single line. To make it easier to read, you can format it with jq, a separate tool that formats JSON. Add `-s` after `curl`, and add `| jq` at the end of the command.

    ```bash
    curl -s "https://api.open-meteo.com/v1/forecast?latitude=25.03&longitude=121.56&current=temperature_2m" | jq
    ```

    :::tip
    On Ubuntu, if jq isn't installed, run `sudo apt install jq -y`, or leave out `-s` and `| jq` in Step 2 and Step 3. The response is the same either way.
    :::

    The formatted response looks similar to this:

    ```json
    {
        "latitude": 25.06151,
        "longitude": 121.5194,
        "generationtime_ms": 0.023365020751953125,
        "utc_offset_seconds": 0,
        "timezone": "GMT",
        "timezone_abbreviation": "GMT",
        "elevation": 18.0,
        "current_units": {
            "time": "iso8601",
            "interval": "seconds",
            "temperature_2m": "°C"
        },
        "current": {
            "time": "2026-12-05T10:15",
            "interval": 900,
            "temperature_2m": 23.2
        }
    }
    ``` 

    :::note
    * Times are in GMT unless a time zone is set, as shown in Step 3.
    * The `latitude` and `longitude` in the response may differ slightly from your request as the API uses the nearest point in its weather grid.
    :::

3. Make a more complex request by adding `&` and a parameter at the end of the URL, inside the quotation marks. To request more values for the same parameter, separate the values with a comma. For all available parameters, refer to [the Open-Meteo API documentation](https://open-meteo.com/en/docs#api_documentation).

    This example adds wind speed and humidity, and returns times in Taiwan time:

    ```bash
    curl -s "https://api.open-meteo.com/v1/forecast?latitude=25.03&longitude=121.56&current=temperature_2m,wind_speed_10m,relative_humidity_2m&timezone=Asia/Taipei" | jq
    ```

    Check the response: `time` should now show Taiwan time, and `current` should include wind speed and humidity.


## Troubleshooting
### Error code 35
If your security software blocks command-line tools like curl from setting up a secure connection, you will receive a `curl: (35) Recv failure: Connection was reset` response.
* Rule out the internet connection by pasting the URL of the server in a browser. For example, https://api.open-meteo.com/v1/forecast?latitude=25.03&longitude=121.56. If the browser shows the response, your security software may be the cause. Check the security or privacy setting on the software to allow command-line tools like curl, or contact your IT admin for further assistance.

### Error: true
If the API cannot process your request, it returns a response with `"error": true` and a `reason` field that describes the problem. 

For example, a misspelled parameter name such as `longgitude` returns this response:

```json
{"reason":"Parameter 'latitude' and 'longitude' must have the same number of elements","error":true}
```

To troubleshoot it:
1. Read the `reason` text and compare it with the parameters in your URL.
2. Check the spelling of the parameter names, such as `latitude` and `longitude`.

## Next steps
To see every parameter and response field for this endpoint, refer to the API reference.

Last tested on December 6, 2026, with Ubuntu on WSL.