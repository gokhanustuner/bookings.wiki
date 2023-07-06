Mr. Joe wants to book the _Luxury Lakeside Lodge_ property, starting from the _Jul 18, 2023_ to _Jul 29, 2023_. He looked at the pictures of the property and he decided to do a booking.

```sh
curl --location 'http://localhost:8080/bookings' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-18",
    "endDate": "2023-07-29",
    "propertyId": 12
}'
```

```json
{
    "id": 1,
    "startDate": "2023-07-18",
    "endDate": "2023-07-29",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "status": "ACTIVE"
}
```

After Mr. Joe's booking to the _Luxury Lakeside Lodge_, Mrs. García, from Madrid, decided to do a booking for the same property. Coincidence! Mrs. García's booking starts at the Mr. Joe's booking end date. As Mr. Joe leave the property in that day, no worries! Mrs. García could do her booking.

```sh
curl --location 'http://localhost:8080/bookings' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-29",
    "endDate": "2023-08-06",
    "propertyId": 12
}'
```

```json
{
    "id": 2,
    "startDate": "2023-07-29",
    "endDate": "2023-08-06",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "status": "ACTIVE"
}
```

However, Mr. Joe's availability of his holiday changed some days later. Mr. Joe wanted to change his booking period between the _Jul 25, 2023_ to _Aug 03, 2023_. Unfortunately, he could not do this because Mrs. García has already taken the availability of property during those days.

```sh
curl --location --request PUT 'http://localhost:8080/bookings/1' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-25",
    "endDate": "2023-08-03"
}'
```

```json
{
    "message": "Property with id 12 is unavailable during the time you requested for booking.",
    "exception": "PropertyUnavailableException"
}
```
Mr. Joe had to cancel his booking. Anyway... Mr. Joe can pick an available date later.

```sh
curl --location --request DELETE 'http://localhost:8080/bookings/1'
```

```json
{
    "id": 1,
    "startDate": "2023-07-18",
    "endDate": "2023-07-29",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "status": "CANCELLED"
}
```

Meanwhile, something went wrong at the _Luxury Lakeside Lodge_. One night, one of the guests started to kick to the walls with a hammer. Property manager Mrs. Anderson was very sad. However, she could not accept guests when the property is in this situation. She had to block the property and all guests' bookings during the block time were cancelled due to the block period.

```sh
curl --location 'http://localhost:8080/blocks' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-25",
    "endDate": "2023-08-02",
    "propertyId": 12,
    "reasonId": 3
}'
```

```json
{
    "id": 1,
    "startDate": "2023-07-25",
    "endDate": "2023-08-02",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "reason": {
        "id": 3,
        "description": "Renovation of the entire property."
    },
    "status": "ACTIVE"
}
```

Because of the block at the _Luxury Lakeside Lodge_ property, Mrs. García received a notification regarding her booking's automatic cancellation. She got angry when she saw this notification and checked her booking again. She saw that her booking status was _CANCELLED_.

```sh
curl --location 'http://localhost:8080/bookings/2'
```

```json
{
    "id": 2,
    "startDate": "2023-07-29",
    "endDate": "2023-08-06",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "status": "CANCELLED"
}
```

She tried to recreate her booking. Of course, she could not. She had to consider another booking period.
```sh
curl --location --request POST 'http://localhost:8080/bookings/2'
```

```json
{
    "message": "Property with id 12 is blocked during the time you requested for booking.",
    "exception": "PropertyBlockedException"
}
```

Meanwhile, the _Luxury Lakeside Lodge_ property's manager Mrs. Anderson completed the maintenance of the property earlier. She immediately removed the block!

```sh
curl --location --request DELETE 'http://localhost:8080/blocks/1'
```

```json
{
    "id": 1,
    "startDate": "2023-07-25",
    "endDate": "2023-08-02",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "reason": {
        "id": 3,
        "description": "Renovation of the entire property."
    },
    "status": "CANCELLED"
}
```

Mrs. García has been notified regarding the availability of the property. Although she got very angry about the auto-cancellation of her booking, she was willing to have her holiday at _Luxury Lakeside Lodge_.

During this time, Mr. Joe's road-blockers on his first holiday period disappeared. So, he was able to recreate his booking for the same dates.

Mrs. García recreates her booking first.

```sh
curl --location --request POST 'http://localhost:8080/bookings/2'
```

```json
{
    "id": 3,
    "startDate": "2023-07-29",
    "endDate": "2023-08-06",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "status": "ACTIVE"
}
```

This was a new booking, which was derived from the cancelled booking. However, the period and the property were all the same!

Then Mr. Joe recreates his booking.

```sh
curl --location --request POST 'http://localhost:8080/bookings/1'
```

```json
{
    "id": 4,
    "startDate": "2023-07-18",
    "endDate": "2023-07-29",
    "property": {
        "id": 12,
        "name": "Luxury Lakeside Lodge"
    },
    "status": "ACTIVE"
}
```

Despite the chaotic process, everybody could do their bookings.