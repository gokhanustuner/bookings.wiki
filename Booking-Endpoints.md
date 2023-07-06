## Create Booking
### Request Params
* **startDate (Required):** A string formatted with `yyyy-MM-dd` format.

* **endDate (Required):** A string formatted with `yyyy-MM-dd` format.

* **propertyId (Required):** A numeric value between 1 and 21.

```sh
curl --location 'http://localhost:8080/bookings' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-22",
    "endDate": "2023-07-28",
    "propertyId": 4
}'
```

```json
{
    "id": 1,
    "startDate": "2023-07-22",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "status": "ACTIVE"
}
```

## Update Booking
### Request Params
* **startDate (Required):** A string formatted with `yyyy-MM-dd` format.

* **endDate (Required):** A string formatted with `yyyy-MM-dd` format.

### Path Variables
* **bookingId (Required):** A numeric value.

```sh
curl --location --request PUT 'http://localhost:8080/bookings/1' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-24",
    "endDate": "2023-07-28"
}'
```

```json
{
    "id": 1,
    "startDate": "2023-07-24",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "status": "ACTIVE"
}
```

## Get Booking
### Path Variables
* **bookingId (Required):** A numeric value.

```sh
curl --location 'http://localhost:8080/bookings/1'
```

```json
{
    "id": 1,
    "startDate": "2023-07-24",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "status": "ACTIVE"
}
```

## List Bookings
```sh
curl --location 'http://localhost:8080/bookings'
```

```json
[
    {
        "id": 1,
        "startDate": "2023-07-24",
        "endDate": "2023-07-28",
        "property": {
            "id": 4,
            "name": "Lakeside Manor"
        },
        "status": "ACTIVE"
    },
    {
        "id": 2,
        "startDate": "2023-07-22",
        "endDate": "2023-07-28",
        "property": {
            "id": 6,
            "name": "Serene Forest Cabin"
        },
        "status": "ACTIVE"
    }
]
```

## Cancel Booking
### Path Variables
* **bookingId (Required):** A numeric value.

```sh
curl --location --request DELETE 'http://localhost:8080/bookings/1'
```

```json
{
    "id": 1,
    "startDate": "2023-07-24",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "status": "CANCELLED"
}
```

## ReCreate Booking
### Path Variables
* **bookingId (Required):** A numeric value.
```sh
curl --location --request POST 'http://localhost:8080/bookings/1'
```

```json
{
    "id": 3,
    "startDate": "2023-07-24",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "status": "ACTIVE"
}
```