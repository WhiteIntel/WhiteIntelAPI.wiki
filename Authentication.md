# Authentication API

## Description
The Authentication API allows users to obtain an API key by sending a POST request with their credentials. This API key is required for accessing other protected endpoints in the system.

## Endpoint
`POST /api/authenticate`

## Parameters

| Name        | Type   | Required | Description                             |
|-------------|--------|----------|-----------------------------------------|
| username    | string | Yes      | The username of the user                |
| password    | string | Yes      | The password of the user                |

## Sample Request

### Request URL

POST /api/authenticate


### Request Body
```json
{
    "username": "exampleUser",
    "password": "examplePassword"
}
```

### Sample Success Response
```json
{
    "success": true,
    "api_key": "abc123def456ghi789jkl012mno345pqr678stu"
}
```

### Sample Error Response
```json
{
    "success": false,
    "error": "Invalid username or password"
}
```

### Example using Curl
```bash
curl -X POST https://yourdomain.com/api/authenticate \
     -H "Content-Type: application/json" \
     -d '{
           "username": "exampleUser",
           "password": "examplePassword"
         }'
```