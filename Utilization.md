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

A complete description of the REST API is provided using [Swagger UI](https://swagger.io/tools/swagger-ui/). From welcome page it can be reach from "_Swagger UI_" links group under "_TSDSystem_".

## Authorization through JWT tokens (JSON Web Tokens)
If requests to the web service are made from the web interface provided, the authorizations and permissions assigned to users are recognized through the information contained in the session (valued during login into the interface).
Any other request that does not come from the web interface requires an authorization **token**.

To obtain a token, the REST web service sets up the following endpoint:

http://localhost/tsdws/token

### HTTP call example (POST):
>
```
POST /tsdws/token HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Content Length: 61
email=useremail%40mail.provider&password=mypassword
```
### Successfully responded:
```
{"error":null,"statusCode":201,"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjI0LCJuYmYiOjE2NTcxOTM0MDAsImV4cCI6MTY1OTc4NTQwMH0.yZP7bsgLYgn_4Ys4fQ iuvL2Y5mPF4PpyP3YQ1CGAF74"}
```
In the previous example the user requests the most generic token type. In response to this request, the service will return a token in which the user's `id` will be inserted into the payload, to allow the web service to carry out the appropriate checks on the user's permissions.
>To view the contents of the payload clearly, you can use the page provided by the [JWT] website (https://jwt.io/). Simply paste the token into the text area titled "*Encoded*" to read the decoded content in the text area titled "*Decoded*".

It is also possible to generate more "specific" tokens, which will directly incorporate the permissions assigned to the user within the payload, passing the *scope* of the token to the request (for details see the [Swagger] interface (https://localhost/swagger-ui/dist/tsdsystem.php#/token/post_token)). 

If you want, for example, to get a specific token to read time series, then you can specify the *scope* `timeseries-read` or `timeseries-edit` for writing. **Example**:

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
The example shown indicates that the series with name (`name`) "*weather_metrics*" must be saved in a specific `schema` (or catalog) named "*test*" (if it does not exist it creates it), and has a sampling rate of 60 seconds ( see `sampling` field - *used by the TimescaleDB database to understand what type of partitioning to use for the tables that will contain the values*).

The `columns` field lists the metrics related to the time series (e.g. in the case of multiparametric series). It is represented by an array of pairs (`name`, `type`), where only lowercase letters, numbers and underscores are allowed for `name` (*string* of length < 255 characters). `type` ( *string*) indicates any numeric format accepted by PostGreSQL (in this framework limited only to *smallint* | *integer* | *double precision*). **In the most common case it is an array of length = 1** (univariate series).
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