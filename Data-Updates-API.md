# Username Leaks API

## Description
Data updates API can be used for retrieving data showed in https://whiteintel.io/data-updates page.

## Endpoint
`POST /api/get_data_update_statistics.php`

## Required Headers

| Name          | Description                  |
|---------------|------------------------------|
| Content-Type  | Must be set to `application/json` |

## Parameters

| Name                | Type   | Required | Default                 | Description                                                                       |
|---------------------|--------|----------|-------------------------|-----------------------------------------------------------------------------------|
| apikey              | string | Yes      | N/A                     | Your API key.                           |
## Sample Request

### Request URL

POST /api/get_data_update_statistics.php

```json
{
    "apikey": "your api key"
}
```

### Example Success Response

```json
{"stats":[{"dates":"2024.04.01 - 2024.04.07","content":"658,243 compromised devices are recorded."},{"dates":"2024.04.08 - 2024.04.14","content":"114,150 compromised devices are recorded."},{"dates":"2024.04.14 - 2024.04.21","content":"185,075 compromised devices are recorded."},{"dates":"2024.04.22 - 2024.04.28","content":"181,525 compromised devices are recorded."},{"dates":"2024.04.29 - 2024.05.05","content":"69,035 compromised devices are recorded."},{"dates":"2024.05.06 - 2024.05.12","content":"321,903 compromised devices are recorded."},{"dates":"2024.05.12 - 2024.05.19","content":"176,000 compromised devices are recorded."},{"dates":"2024.05.19 - 2024.05.26","content":"109,677 compromised devices are recorded."},{"dates":"2024.05.26 - 2024.06.03","content":"489,899 compromised devices are recorded."}]}
```

### Example Error Response

```json
{"error":"Generic error message."}
```

## Code Examples

Example with Curl

```bash
curl -X POST https://whiteintel.io/api/get_data_update_statistics.php \
     -H "Content-Type: application/json" \
     -d '{
           "apikey": "yourapikey"
         }'
```

Example with Python

```python

import requests

url = "https://whiteintel.io/api/get_data_update_statistics.php"
payload = {
    "apikey": "yourapikey"
}
headers = {
    "Content-Type": "application/json"
}

response = requests.post(url, json=payload, headers=headers)

if response.status_code == 200:
    print("Response:", response.json())
else:
    print("Failed to retrieve data updates", response.status_code, response.text)

```

