# JWT structure

[JSON Web Token](https://jwt.io/) (JWT) is an open standard ([RFC 7519](https://tools.ietf.org/html/rfc7519)) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object (https://jwt.io/introduction/). This information can be verified and trusted because it is digitally signed (JWS, [RFC 7515](https://tools.ietf.org/html/rfc7515)). JWTs can be signed using a secret (with the HMAC algorithm – [RFC 2104](https://tools.ietf.org/html/rfc2104)) or a public/private key pair using RSA [4]. 

The JWT is a security token (or string) designed to contain all the information (claims) that the server needs in order to authorize a request. For example, it may contain the user's ID or e-mail address, the token expiration date (therefore of the user authentication), the user's privileges (if he is an administrator or a normal user) and other customizable information, according to the application context. 

Here is an example of a JWT token:
```
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiMSIsInRpbWUiOjE1NzQwOTI2NzV9.OMKykcfk9kRdp46dpNuR9hh1UODvrfIKhZMEUEeSPEQ
```

A token consists of three parts, separated by dots (`.`):
1. [Header](#header)
2. [Payload](#payload)
3. [Signature](#signature)

In each part, data are organized in standard JSON format and encoded with the Base64 method ([RFC 4648](https://tools.ietf.org/html/rfc4648)). Finally, the three parts are concatenated using dots.

## Header
The header typically consists of two parts: 
1. the type of the token (`typ`), which is JWT, 
2. and the signing algorithm being used (`alg`), such as `HMAC+SHA256` ([RFC 4634](https://tools.ietf.org/html/rfc4634)) or `RSA`:
```
{
  "typ": "JWT",
  "alg": "HS256"
}
```
In our implementation we used the `HMAC+SHA256` algorithm.

## Payload
The second part of the token is the payload, which contains the claims. This part varies by the context. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: 
- **Registered**: a set of predefined claims that are not mandatory but recommended, to provide a set of useful, interoperable claims. Some of them are `iss` (_issuer_), `exp` (_expiration time_), `sub` (_subject_), `aud` (_audience_), and others.
- **Public**: these claims can be freely defined. To avoid collisions they should be defined in the [IANA JSON Web Token Registry](https://www.iana.org/assignments/jwt/jwt.xhtml).
- **Private**: These are custom claims created to share information between parties agreeing on using them and are neither registered or public claims.
In our example, the decoded payload contains private claims only:
```
{
  "user_id": "16",
  "nbf": 1670858583,
  "exp": 1673450583,
  "rights": {
    "resources": {
	"channels": {
        …
      }
	…
	"timeseries": {
        "ip": [ … ],
        "read": {
          "enabled": true
        },
        "permissions": {
          "target" : "nets",
	    "id" : [ … ],
          "priority" : 0,
	    "settings" : {
            "last_days": false,
            "start_period": "2022-01-01",
            "end_period": "2022-07-01",
            "number_of_days": null
          },
        }
      }
    }
  }
}
```
where `user_id` uniquely identifies the token's user, and `nbf` relates to the token's generation time. Note that all the information contained in the header and in the payload parts can be read by anyone just decoding it by the `base64` method. Therefore, it is advisable to avoid "secret" information in these parts.

## Signature
To ensure the validity of a token, a JWT is "signed" on server side. The signature allows the server to recognize the authenticity of the token. The string contained into the signature part is encoded using the method indicated at key `alg`, in the header part. In our example, to add the signature with the `HMAC+SHA256` method, the following inputs are required:
1. `base64` encoding of the header;
2. `base64` encoding of the payload;
3. a secret key that only the server knows