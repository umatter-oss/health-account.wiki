# Health Account

## Preamble

Welcome to the health account wiki, here are several documents about health account service.

- [Functional](https://github.com/umatter-oss/health-account/wiki/Functional)
- [Technical](https://github.com/umatter-oss/health-account/wiki/Technical)

## Requirements

Every new features must be technically analyzed and documented.

## Model
```json
{
    "uuid": "018f57bc-4dbd-7197-bb30-17c3dfe07d14",
    "identities": [
        {
            "uuid": "018f57bd-a610-764d-8a83-3976d611be20",
            "type": "electronic_address",
            "prefix": "john-dupont",
            "domain": "email.com",
            "primary": true,
            "createdAt": "2012-04-23T18:25:43.511Z"
        },
        {
            "uuid": "018f57c0-4dd8-78a3-a8a0-dafc1aec9ea0",
            "type": "electronic_address",
            "prefix": "john-dupont15",
            "domain": "email2.com",
            "primary": false,
            "createdAt": "2012-01-23T08:15:12.511Z"
        },
        {
            "uuid": "018f57c2-1018-79df-8b93-8e6cfb25d4fe",
            "type": "phone_number",
            "code": "33",
            "number": "0648596878",
            "primary": true,
            "createdAt": "2012-01-23T08:15:12.511Z"
        },
        {
            "uuid": "018f57d1-46cf-7316-b722-04de9d3667f9",
            "type": "phone_number",
            "code": "1",
            "number": "5551234567",
            "primary": false,
            "createdAt": "2012-01-23T08:15:12.511Z"
        }
    ],
    "secrets": [
        {
            "uuid": "018f57d1-dfff-7891-8918-fdcdfbb29465",
            "type": "password",
            "value": "$2a$10$H2kchblHH8Vnz7J2J77iQOGUwrS612RSRfmZHfKGt4531ruMUxWxe",
            "primary": false,
            "createdAt": "2012-01-23T08:15:12.511Z"
        },
        {
            "uuid": "018f57d3-9d1b-73f4-90ae-77d3bc2aae16",
            "type": "password",
            "value": "$2a$10$F/S5VLD0FsWO/EyeZ1GBQuZQEiGeR8HX00StTqehukRFDJvgYD6aa",
            "primary": true,
            "createdAt": "2012-06-28T18:56:25.511Z"
        }
    ]
}
```