The operations reported below point to the `localhost` host, assuming the execution of requests on the same machine where the service is installed.

# User registration
The system will initially recognize only one *super-admin* user, identified by the `ADMIN_EMAIL` and `ADMIN_PASSWORD` environment variables set in the `.env` file, who is granted any type of operation.

From the welcome page (http://localhost/tsdws/) go to "_Sign in_" link. In the bottom side of the login form click on "_Sign up here_" and then compile the proposed registration form.

![image](https://github.com/ingv-oe-dev/tsdsystem/assets/43577958/933e6250-21d0-43a4-a617-0ee40fe4b0a3)

>**Note for adminstrator**: if the SMTP configuration has been correctly set within the `.env` file, the system will send:
>1. a registration email to the user who wishes to register
>1. an email to the administrator (at the address indicated in `ADMIN_EMAIL` in the `.env` file) containing a link to confirm registration and enable the registered user to access the interface with minimal permissions.
>
>All users will be identified by a numeric ID (integer) that administrator can use in REST API endpoints

## [GUIDE FOR ADMIN] Authorize the user to manipulate the Timeseries resource
To ensure that a user can record a new time series, enter values and read its contents, it is necessary to configure the relevant permissions. 
This can be done by user interface from welcome page (http://localhost/tsdws/) selecting from "_Web GUI_" links group "_Resources edit forms_" and then "_Add/edit **Permissions**_" in the new window page.

The equivalent operation can be done by REST API with a command like the following (example in cURL):
```
curl -X 'POST' \
  'https://localhost/tsdws/users/<USER_ID>/permissions' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "settings": {
      "timeseries": {
        "edit": {
          "enabled": true
        },
        "read": {
          "enabled": true
        }
      }
  },
  "active": true
}'
```

The model for the permissions is described by the [JSON schema](https://json-schema.org/) provided at the following url: https://github.com/ingv-oe-dev/tsdsystem/blob/master/src/tsdws/json-schemas/resource_permissions.json

# Using REST API

A complete description of the REST API is provided by [Swagger UI](https://swagger.io/tools/swagger-ui/). From welcome page it can be reached under "_Swagger UI_" links group, by selecting "_TSDSystem_".

## Authorization through JWT tokens (JSON Web Tokens)
If requests to the web service are made from the web interface, the authorizations and permissions assigned to users are recognized by the system through the information contained into session variables (valued during login into the interface).
Any other request that does not come from the web interface requires an authorization **token**.

To obtain a token, the REST web service sets up the following endpoint:

http://localhost/tsdws/token

### HTTP request example (POST):
>
```
POST /tsdws/token HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Content Length: 61
email=useremail%40mail.provider&password=mypassword
```
### Successfull response:
```
{"error":null,"statusCode":201,"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjI0LCJuYmYiOjE2NTcxOTM0MDAsImV4cCI6MTY1OTc4NTQwMH0.yZP7bsgLYgn_4Ys4fQ iuvL2Y5mPF4PpyP3YQ1CGAF74"}
```
In the previous example the user requests the most generic token type. In response to this request, the service will return a JSON containing the token string. The token string, encoded using the [JWT](https://jwt.io/) algorithm, contains the user `id` into the _payload_ section, and allow the web service to carry out the appropriate checks for the user's permissions.
>To view the contents of the payload clearly, you can use the page provided by the [JWT] website (https://jwt.io/). Simply paste the token into the text area titled "*Encoded*" to read the decoded content in the text area titled "*Decoded*".

It is also possible to generate more "specific" tokens, which will directly incorporate the permissions assigned to the user within the payload, passing the *scope* of the token to the request (for details see the [Swagger] interface (https://localhost/swagger-ui/dist/tsdsystem.php#/token/post_token)). 

If you want, for example, to get a specific token to read time series, then you can specify the *scope* `timeseries-read`, or `timeseries-edit` for writing. **Example**:

```
POST /tsdws/token HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Content Length: 61
email=useremail%40mail.provider&password=mypassword&scope=timeseries-edit
```
Once you have the JWT token, put it in the `Authorization` field of the header of the HTTP requests.

## Record a new Timeseries
Recording a new time series can be done via the endpoint:

http://localhost/tsdws/timeseries

passing a JSON like the one shown below.

### HTTP call example (POST):
```
POST /tsdws/timeseries HTTP/1.1
Host: localhost
Authorization: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjI0LCJuYmYiOjE2NTcxOTM0MDAsImV4cCI6MTY1OTc4NTQwMH0.yZP7bsgLYgn_4Ys4fQ iuvL2Y5mPF4PpyP3YQ1CGAF74
Content-Type: application/json
Content Length: 496
{
     "schema": "test",
     "name": "weather_metrics",
     "sampling": 60,
     "columns": [
         {
             "name":"temp_c",
             "type":"double precision"
         },
         {
             "name":"pressure_hpa",
             "type":"double precision"
         },
         {
             "name":"humidity_percent",
             "type":"double precision"
         },
         {
             "name":"wind_speed_ms",
             "type":"double precision"
         }
     ]
}
```
In this example a time series with name (`name`) "*weather_metrics*" will be saved in a specific `schema` (or catalog) named "*test*" (if it does not exist, the server creates it). The requests also specify that the time series has a sampling rate of 60 seconds ( see `sampling` field - *used by the TimescaleDB database to understand what type of partitioning to use for the tables that will contain the values*).

The `columns` field lists the metrics related to the time series (e.g. in the case of multiparametric series). It is represented by an array of pairs (`name`, `type`) where only lowercase letters, numbers and underscores are allowed for `name` (*string* of length < 255 characters), while `type` ( *string*) indicates any numeric format accepted by PostGreSQL (in this framework limited only to *smallint* | *integer* | *double precision*). **In the most common case it is an array of length = 1** (univariate series).
> **It is not necessary to indicate the time column** (created by default with the name `time`).

If the `columns` field is not specified, the web service will use `value` as the default column (assuming it is a univariate series), of the type:
```
"columns": [
     {
         "name":"value",
         "type":"double precision"
     }
]
```
### Successfull response
The successful response to the above request will be a JSON like the following:
```
{
     "params": {
         "schema": "test",
         "name": "weather_metrics",
         "sampling": 60,
         "columns": [
             {
                 "name": "temp_c",
                 "type": "double precision"
             },
             {
                 "name": "pressure_hpa",
                 "type": "double precision"
             },
             {
                 "name": "humidity_percent",
                 "type": "double precision"
             },
             {
                 "name": "wind_speed_ms",
                 "type": "double precision"
             }
         ],
         "metadata": {
             "columns": [
                 {
                     "name": "temp_c",
                     "type": "double precision"
                 },
                 {
                     "name": "pressure_hpa",
                     "type": "double precision"
                 },
                 {
                     "name": "humidity_percent",
                     "type": "double precision"
                 },
                 {
                     "name": "wind_speed_ms",
                     "type": "double precision"
                 }
             ]
         }
     },
     "data": {
         "status": true,
         "rows": 1,
         "id": "985dc570-7298-4ae6-b4f9-1546d51b879a",
         "mapping_result": {
             "status": true
         }
     },
     "error": null,
     "statusCode": 201
}
```
The main information resides in the `data` field, which indicates the `id` of the new recorded time series.
>**Note**: If a time series with the same `schema` and `name` already exists, then the request will respond with a `"statusCode":207`, indicating that no new records were inserted. Moreover, the `data` field of the response will indicate `"rows":0` and the content of `id` field will be the identifier of the time series already registered with the same `schema` and `name`.

## List of recorded Timeseries
The same endpoint:

http://localhost/tsdws/timeseries

can be used to make an HTTP `GET` request to obtain the list of all recorded time series.
```
GET /tsdws/timeseries HTTP/1.1
Host: localhost
Authorization: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjE2LCJuYmYiOjE2NTcxOTM2NDUsImV4cCI6MTY1OTc4NTY0NX0.dwqyDfFLH7MDnXi2bOJWuGsYf8kNcwEcIg2 IUBecOyU
Content-Type: application/json
```

## Insert values on a recorded Timeseries
Inserting the values of a time series can be done via an HTTP `POST` request to the URL composed as follows:

http://localhost/tsdws/timeseries/{id}/values?insert=[IGNORE|UPDATE]

passing the time series identifier as `{id}`, and a JSON in the body of the request as shown below.

### HTTP call example (POST):
```
POST /tsdws/timeseries/985dc570-7298-4ae6-b4f9-1546d51b879a/values?insert=IGNORE HTTP/1.1
Host: localhost
Authorization: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjE2LCJuYmYiOjE2NTcxOTM2NDUsImV4cCI6MTY1OTc4NTY0NX0.dwqyDfFLH7MDnXi2bOJWuGsYf8kNcwEcIg2 IUBecOyU
Content-Type: application/json
Content Length: 286

{
     "columns": ["time","temp_c","pressure_hpa"],
     "data": [
         ["2022-01-04 15:26:00",100,70],
         ["2022-01-04 15:27:00",10,55],
         ["2022-01-04 15:28:00",null,155]
     ]
}
```
### Successfull response:
```
{
     "params": null,
     "data": {
         "status": true,
         "rows": 3,
         "updatedTimeseriesTable": true
     },
     "error": null,
     "statusCode": 201
}
```
> As you can see from the above example, it is possible to add the `insert` parameter to the URL querystring, which tells the server what to do if records with the same timestamp exists. `IGNORE` or `UPDATE` can be used as values for the `insert` parameter. Using `IGNORE` the system will not overwrite records where it finds a timestamp collision, using `UPDATE` will. By default, if not indicated the insertion type is `IGNORE`.

The main information resides in the `data` field, which indicates the number of records correctly inserted (`rows` field).
> **_IMPORTANT NOTE:_**
>
> Until commit [41940d9e](https://github.com/ingv-oe-dev/tsdsystem/tree/41940d9e8bbfd072777b2450feaa13d98afcf9f0) [tag: `LAST_NO_TZD`] of the `master` branch version of the GitHub repositories, the date format including the Time Zone Designator [(TZD)](https://www.w3.org/TR/NOTE-datetime) is accepted but not managed, in the sense that it does not consider the TZD part, because the tables are created with "`time`" column of type `TIMESTAMP WITHOUT TIME ZONE`.
>
> Starting from subsequent versions (including the current version) the TZD is managed, but the user who records the time series must take care to indicate to the system that the TZD is specified in timestamps of the inserted values.
>
> To do this, the user registering the time series must set the `with_tz` field (boolean = `TRUE`). In this case the underlying PostGreSQL table will be created with a "`time`" column of type `TIMESTAMP WITH TIME ZONE` and the values returned during data requests will be returned with the TZD used.
>
> **Default**: If this option is not used or if `with_tz` = `FALSE` is specified, the system will treat the times as **UTC** saving them in a "`time`" column of type `TIMESTAMP WITHOUT TIME ZONE`.