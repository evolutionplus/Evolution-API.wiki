# API Evolution+ documentation

## Initialization
To work with the API, initialization is required using the private key and account ID.

### Method

POST `evolution.plus/api/access_token`

### Parameters

| Parameter       | Type    | Description               |
| ------------- | ------- | ------------------------- |
| account_id    | Number  | Evolution+ account ID |
| secret_code   | String  | Evolution+ secret code     |

### Result

Returns an array with an authorization token and token lifetime (60 minutes). The authorization token should be specified in all subsequent methods. 

| Parameter       | Type    | Description               |
| ------------- | ------- | ------------------------- |
| access_token  | String  | Authorization token       |
| timelife      | Number  | Token lifetime, seconds   |




## Actions
Getting a list of user actions according to the specified parameters.

### Method

POST `evolution.plus/api/method/action.get`

### Parameters

| Parameter       | Type    | Description               |
| ------------- | ------- | ------------------------- |
| date1    | UNIXTIME  | Data selection start date |
| date2   | UNIXTIME  | Data selection end date     |
| id    | Number  | Action ID |
| event_code   | String  | Action type code     |
| ext_id    | String  | Action external code |
| user_id   | Number  | User ID     |

### Result

Returns an array of actions according to the specified data selection parameters.  

| Parameter       | Type    | Description               |
| ------------- | ------- | ------------------------- |
| id  | Number  | Action ID       |
| ext_id      | String  | Action external code   |
| code  | String  | Action type code       |
| name      | String  | Action name  |
| date  | Date/Time  | Action date and time       |
| user_id      | Number  | User ID   |



