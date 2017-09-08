# API Evolution+ documentation

## Initialization
To work with the API, initialization is required using the private key and account ID.

### Method

POST `evolution.plus/api/access_token`

### Parameters

| Returns       | Type    | Description               |
| ------------- | ------- | ------------------------- |
| account_id    | Number  | Evolution.Plus account ID |
| secret_code   | String  | Passcode                  |

### Returns

Returns an array with an authorization token and token lifetime (60 minutes). The authorization token should be specified in all subsequent methods. 

| Returns       | Type    | Description               |
| ------------- | ------- | ------------------------- |
| access_token  | String  | Authorization token       |
| timelife      | Number  | Token lifetime, seconds   |