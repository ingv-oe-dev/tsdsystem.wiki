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

## Register a new Timeseries
The registration of a new time series can be done via the endpoint:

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

## List of registered Timeseries
The same endpoint:

http://localhost/tsdws/timeseries

can be used to make an HTTP `GET` request to obtain the list of all registered time series.
```
GET /tsdws/timeseries HTTP/1.1
Host: localhost
Authorization: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjE2LCJuYmYiOjE2NTcxOTM2NDUsImV4cCI6MTY1OTc4NTY0NX0.dwqyDfFLH7MDnXi2bOJWuGsYf8kNcwEcIg2 IUBecOyU
Content-Type: application/json
```

## Insert values for a registered Timeseries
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

## Read values of a Timeseries
To read the inserted values, the same endpoint is always used:

http://localhost/tsdws/timeseries/{id}/values

but the HTTP request is of type `GET`.
In the *querystring* part of the URL it is possible to pass some parameters to specify for example the desired period, sampling, the type of aggregation function etc. For details, see the [Swagger](https://localhost/swagger-ui/dist/tsdsystem.php#/timeseries/get_timeseries__id__values) interface provided.

### HTTP (GET) call example (timeseries described by 16 columns):
```
GET /tsdws/timeseries/063f7a37-67e2-403c-adcd-9e0804d3d6ea/values?request_id=33443847-2369-46b3-95bf-f807c45e021b&title=%20Untitled%20request%20-%200&id=063f7a37-67e2-403c-adcd-9e0804d3d6ea&aggregate=AVG&time_bucket=5%20minutes&columns%5B%5D=b0_5&starttime=2023-09-20%2009%3A00%3A00&endtime=2023-09-20%2010%3A00%3A00 HTTP/1.1
Host: localhost
Authorization: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjE2LCJuYmYiOjE2NTcxOTM2NDUsImV4cCI6MTY1OTc4NTY0NX0.dwqyDfFLH7MDnXi2bOJWuGsYf8kNcwEcIg2 IUBecOyU
```
### Successfull response:
```
{
    "params": {
        "id": "063f7a37-67e2-403c-adcd-9e0804d3d6ea",
        "request_id": "33443847-2369-46b3-95bf-f807c45e021b",
        "aggregate": "AVG",
        "time_bucket": "5 minutes",
        "columns": [
            {
                "name": "b0_5"
            }
        ],
        "starttime": "2023-09-20 09:00:00",
        "endtime": "2023-09-20 10:00:00",
        "exact_match": false,
        "transpose": false,
        "timeformat": "ISO8601"
    },
    "data": {
        "timestamp": [
            "2023-09-20T09:00:00.000+00:00",
            "2023-09-20T09:05:00.000+00:00",
            "2023-09-20T09:10:00.000+00:00",
            "2023-09-20T09:15:00.000+00:00",
            "2023-09-20T09:20:00.000+00:00",
            "2023-09-20T09:25:00.000+00:00",
            "2023-09-20T09:30:00.000+00:00",
            "2023-09-20T09:35:00.000+00:00",
            "2023-09-20T09:40:00.000+00:00",
            "2023-09-20T09:45:00.000+00:00",
            "2023-09-20T09:50:00.000+00:00",
            "2023-09-20T09:55:00.000+00:00"
        ],
        "b0_5": [
            0.13819628571428572,
            0.10722853333333335,
            0.1266392,
            0.12639542857142858,
            0.12052273333333335,
            0.1045535,
            0.13867571428571426,
            0.11224946666666669,
            0.15531275,
            null,
            null,
            null
        ]
    },
    "error": null,
    "statusCode": 200,
    "additional_info": {
        "id": "063f7a37-67e2-403c-adcd-9e0804d3d6ea",
        "sampling": 20,
        "public": true,
        "with_tz": false,
        "first_time": null,
        "last_time": "2023-09-20T09:42:34.000+00:00",
        "last_value": {
            "b0_5": 0.121192,
            "b1_5": 0.141458,
            "b2_5": 0.20065,
            "b3_5": 0.147016,
            "b4_5": 0.111744,
            "b5_5": 0.109721,
            "b6_5": 0.094341,
            "b7_5": 0.04689,
            "b8_5": 0.030813,
            "b9_5": 0.025644,
            "time": "2023-09-20T09:42:34",
            "b10_5": 0.023847,
            "b11_5": 0.015912,
            "b12_5": 0.015657,
            "b13_5": 0.01404,
            "b14_5": 0.031897,
            "b15_5": 0.02105
        },
        "n_samples": 828700,
        "metadata": {
            "columns": [
                {
                    "name": "b0_5",
                    "type": "double precision"
                },
                {
                    "name": "b1_5",
                    "type": "double precision"
                },
                {
                    "name": "b2_5",
                    "type": "double precision"
                },
                {
                    "name": "b3_5",
                    "type": "double precision"
                },
                {
                    "name": "b4_5",
                    "type": "double precision"
                },
                {
                    "name": "b5_5",
                    "type": "double precision"
                },
                {
                    "name": "b6_5",
                    "type": "double precision"
                },
                {
                    "name": "b7_5",
                    "type": "double precision"
                },
                {
                    "name": "b8_5",
                    "type": "double precision"
                },
                {
                    "name": "b9_5",
                    "type": "double precision"
                },
                {
                    "name": "b10_5",
                    "type": "double precision"
                },
                {
                    "name": "b11_5",
                    "type": "double precision"
                },
                {
                    "name": "b12_5",
                    "type": "double precision"
                },
                {
                    "name": "b13_5",
                    "type": "double precision"
                },
                {
                    "name": "b14_5",
                    "type": "double precision"
                },
                {
                    "name": "b15_5",
                    "type": "double precision"
                }
            ]
        }
    },
    "records": 12
}
```
Again, the main information resides in the `data` field, composed of an array for each requested column of the series (_in this example only one `b0_5` of the twelve columns is requested_). The column relating to time is indicated with the `timestamp` key, while the other columns (of values) refer the name assigned during registration.
>**Note**: The default name for univariate series is `value`, so in the most common case the `data` field will be in the following format:
>```
>"data": {
>     {
>         "timestamp": [],
>         "value": []
>     }
>}
>```
The `params` field of the response summarizes the type of request in JSON format. Note that some parameters values are not necessarily specified by the user, but they take a default value, such as `transpose` (by default `false`). In particular, regarding this last parameter, if it is set to `true`, the response to the request will be like the following (see `data` "transposed"):
```
{
  "additional_info": { ... }, // hidden for brevity
  "data":
    [
      {
      "b0_5": 1,38196285714286E+16.0,
      "timestamp": "2023-09-20T09:00:00.000+00:00"
      },
      {
      "b0_5": 1,07228533333333E+16.0,
      "timestamp": "2023-09-20T09:05:00.000+00:00"
      },
      {
      "b0_5": 1266392.0,
      "timestamp": "2023-09-20T09:10:00.000+00:00"
      },
      {
      "b0_5": 1,26395428571429E+16.0,
      "timestamp": "2023-09-20T09:15:00.000+00:00"
      },
      {
      "b0_5": 1,20522733333333E+16.0,
      "timestamp": "2023-09-20T09:20:00.000+00:00"
      },
      {
      "b0_5": 1045535.0,
      "timestamp": "2023-09-20T09:25:00.000+00:00"
      },
      {
      "b0_5": 1,38675714285714E+16.0,
      "timestamp": "2023-09-20T09:30:00.000+00:00"
      },
      {
      "b0_5": 1,12249466666667E+16.0,
      "timestamp": "2023-09-20T09:35:00.000+00:00"
      },
      {
      "b0_5": 1,43132133333333E+16.0,
      "timestamp": "2023-09-20T09:40:00.000+00:00"
      },
      {
      "b0_5": 1094235.0,
      "timestamp": "2023-09-20T09:45:00.000+00:00"
      },
      {
      "b0_5": null,
      "timestamp": "2023-09-20T09:50:00.000+00:00"
      },
      {
      "b0_5": null,
      "timestamp": "2023-09-20T09:55:00.000+00:00"
      }
    ],
  "error": null,
  "params":
    {
    "aggregate": "AVG",
    "columns":
      [
        {
        "name": "b0_5"
        }
      ],
    "endtime": "2023-09-20 10:00:00",
    "exact_match": false,
    "id": "063f7a37-67e2-403c-adcd-9e0804d3d6ea",
    "request_id": "33443847-2369-46b3-95bf-f807c45e021b",
    "starttime": "2023-09-20 09:00:00",
    "time_bucket": "5 minutes",
    "timeformat": "ISO8601",
    "title": " Untitled request - 0",
    "transpose": true
    },
  "records": 12,
  "statusCode": 200
}
```
> Default querystring parameters (if not specified):
> - If `time_bucket` and `aggregate` are not specified, the web server will return all records with `timestamp` between `starttime` and `endtime`, without applying any aggregation (or subsampling) function.
> - If `starttime` and `endtime` are not specified either, the default period selected will be the last 24 hours.
> - If the `columns` array is not specified, the web service will return the values of all metrics (columns).
> - If `timeformat` is not specified, the date format will follow the [ISO 8601](https://www.w3.org/TR/NOTE-datetime) standard.
> - If `transpose` is not specified, the default value is `false` to make the response as small a byte size as possible. In fact, with `transpose=false`, data will be presented per column within the `data` section: one array for the timestamps (`timestamp`), one for _column 1_, one for _column 2_, etc. up to _column N_ (all having the same length). Otherwise the data will be returned in a single array containing many records of the type `{"time": "YYYY-MM-DDThh:mm:ss.000+00:00", "colname1": "val1", "colname2": "val2", ..., "colnameN": "valN"}` (try `transpose=true` to see the difference)

## Upload via CSV file
It is possible to insert data into the TSDSystem by uploading CSV files.

The endpoint to use in this case will be:

http://localhost/tsdws/timeseries/uploadFromFile

If the user chooses to upload data to an already registered time series, then he must indicate the timeseries identifier (`id`), otherwise the input of the request to the web service must contain some necessary information such as ` schema` and `name` and/or other optional ones (`sampling`, `public`, `with_tz`) of the new series to be recorded, similarly to what was seen in the [Register a new Timeseries](#Register-a-new-Timeseries) section, **except for the input `columns`**, which is automatically identified using the `delimiter` parameters.

>**Note**: Column names and data are automatically identified by specifying the `delimiter` to **minimize user input error**.
>
>If the user wants to have control over the definition of the names and types of the columns of the series, he can always first register it via a request POST to http://localhost/tsdws/timeseries and then upload the data via CSV file using the `id` returned from the registration.

Also in this case, the type of data insertion can be of type:
- `IGNORE` (do not replace data for records containing the same timestamp as the input data)
- `UPDATE` (overwrites the data for records containing the same timestamp as the input data).

### CSV file structure
Elements to respect for correct loading of the CSV file:
- The file must have a first header line where the names of the columns are listed.
- Column names can be _"quoted"_ (single or double quote) or not: the quotes will be ignored when reading.
- There must be a column named "`time`" to indicate sampling times (default `UTC`) in a format compatible with the standard [ISO 8601](https://www.w3.org/TR/NOTE-datetime) (the use of the timezone `TZD` depends on previous timeseries registration with `with_tz` input parameter set to `true`).
- Each row must have the same number of columns indicated in the first row and delimited by the character indicated in `delimiter`, which is equivalent to say that each row must contain the same number of delimiter characters.

All _**non-numeric**_ values contained between two delimiter characters will be treated as `NULL` values.

An example is shown below.

#### Preview CSV file
```
"time","pressure_hpa","temp_c"
2022-12-23 12:51:55.527,84.1590,25.1
2022-12-23 12:52:55.527,,24.9
2022-12-23 12:53:55.527,null,25.0
2022-12-23 12:54:55.527,NaN,25.1
2022-12-23 12:55:55.527,84.2189,25.0
2022-12-23 12:56:55.527,84.6172,25.1
2022-12-23 12:57:55.527,84.7179,25.1
2022-12-23 12:58:55.527,84.8600,25.1
...
```

### Example of HTTP call (POST) in `cURL` of an already registered timeseries:
```
curl -X 'POST' \
   'http://localhost/tsdws/timeseries/uploadFromFile' \
   -H 'accept: application/json' \
   -H 'Content-Type: multipart/form-data' \
   -F 'id=02dc3fa2-0699-42f3-9ba3-31d1e31b9a21' \
   -F 'insert=IGNORE' \
   -F 'file=@huge.csv;type=text/csv' \
   -F 'delimiter=,'
```
### Example of successful response:
```
{
   "params": {
     "id": "02dc3fa2-0699-42f3-9ba3-31d1e31b9a21",
     "insert": "IGNORE",
     "delimiter": ",",
     "file": {
       "name": "huge.csv",
       "full_path": "huge.csv",
       "type": "text/csv",
       "tmp_name": "C:\\Windows\\Temp\\phpFACC.tmp",
       "error": 0,
       "size": 1603890
     },
     "timeIdx": 0,
     "columns": [
       {
         "name": "pressure_hpa",
         "type": "double precision"
       },
       {
         "name": "temp_c",
         "type": "double precision"
       }
     ],
     "colnames": [
       "time",
       "pressure_hpa",
       "temp_c"
     ],
     "metadata": {
       "columns": [
         {
           "name": "pressure_hpa",
           "type": "double precision"
         },
         {
           "name": "tempc",
           "type": "double precision"
         }
       ]
     }
   },
   "data": {
    "insertion": {
      "inserted_rows": 0,
      "chunks": [
        {
          "status": true,
          "rows": 0,
          "updatedTimeseriesTable": true,
          "chunk_idx": 10000,
          "chunk_size": 10000
        },
        {
          "status": true,
          "rows": 0,
          "updatedTimeseriesTable": true,
          "chunk_idx": 20000,
          "chunk_size": 10000
        },
        {
          "status": true,
          "rows": 0,
          "updatedTimeseriesTable": true,
          "chunk_idx": 30000,
          "chunk_size": 10000
        },
        {
          "status": true,
          "rows": 0,
          "updatedTimeseriesTable": true,
          "chunk_idx": 40000,
          "chunk_size": 10000
        },
        {
          "status": true,
          "rows": 0,
          "updatedTimeseriesTable": true,
          "chunk_idx": 44641,
          "chunk_size": 4641
        }
      ]
    }
  },
  "error": null,
  "statusCode": 207
}
```

The main information of the response will always reside in the `data` section, which reports the details of the insertion in the `insertion` field, and in `registration` field the eventual registration of a new timeseries.

As you can see from the example, data insertion is carried out *in chunks* of 10000 records at a time, and for each of them the relative outcome is reported.

# Additional information
For any other details on the use of the TSDSystem REST web service, please refer to the [Swagger](http://localhost/swagger/tsdsystem) interface set up by the system itself at the local address of the web interface: http://localhost/swagger/tsdsystem .