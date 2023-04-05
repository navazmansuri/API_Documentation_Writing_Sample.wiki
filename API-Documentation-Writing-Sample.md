Welcome to the API_Documentation_Writing_Sample wiki! This is my API Documentation sample portfolio

# Sample Strip API Documentation

## Introduction
To learn the usage of Stripe API and its function. It is a 'Finance Management' API

## How to open Strip API
You need to register an account on Stripe website and then use the APi base URL and then authenticate the API using Secret_Key.

## How to Authenticate API
You can authenticate the API using Secret_Key
The stripe API supports the following authentication
1. API Key
2. Bearer Token
3. Basic Auth
4. OAuth 1
etc.

### Balance Check on Credit Card
You can use Balance API to check the available balance on the Credit Card.


### Request
`GET` operation is possible only for this request.

Endpoint URL `{{baseUrl}}/v1/balance`

### Response
The response will return the standard code

Response Code `200: OK`
Response Code  `400: Bad Request`


`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "inr",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "inr",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`


### Parameters: You can have the parameters as `Value: Key:`
