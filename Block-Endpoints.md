## Create Block
### Request Params
* **startDate (Required):** A string formatted with `yyyy-MM-dd` format.

* **endDate (Required):** A string formatted with `yyyy-MM-dd` format.

* **propertyId (Required):** A numeric value between 1 and 21.

* **reasonId (Required):** A numeric value between 1 and 5.

```sh
curl --location 'http://localhost:8080/blocks' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-18",
    "endDate": "2023-07-23",
    "propertyId": 4,
    "reasonId": 1
}'
```

```json
{
    "id": 1,
    "startDate": "2023-07-18",
    "endDate": "2023-07-23",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "reason": {
        "id": 1,
        "description": "Self-use of the property."
    },
    "status": "ACTIVE"
}
```

## Update Block
### Request Params
* **startDate (Required):** A string formatted with `yyyy-MM-dd` format.

* **endDate (Required):** A string formatted with `yyyy-MM-dd` format.

* **reasonId (Required):** A numeric value between 1 and 5.

### Path Variables
* **blockId (Required):** A numeric value.

```sh
curl --location --request PUT 'http://localhost:8080/blocks/1' \
--header 'Content-Type: application/json' \
--data '{
    "startDate": "2023-07-20",
    "endDate": "2023-07-28",
    "reasonId": 3
}'
```

```json
{
    "id": 1,
    "startDate": "2023-07-20",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "reason": {
        "id": 3,
        "description": "Renovation of the entire property."
    },
    "status": "ACTIVE"
}
```

## Get Block
### Path Variables
* **blockId (Required):** A numeric value.

```sh
curl --location 'http://localhost:8080/blocks/1'
```

```json
{
    "id": 1,
    "startDate": "2023-07-20",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "reason": {
        "id": 3,
        "description": "Renovation of the entire property."
    },
    "status": "ACTIVE"
}
```

## List Blocks
```sh
curl --location 'http://localhost:8080/blocks'
```

```json
[
    {
        "id": 1,
        "startDate": "2023-07-20",
        "endDate": "2023-07-28",
        "property": {
            "id": 4,
            "name": "Lakeside Manor"
        },
        "reason": {
            "id": 3,
            "description": "Renovation of the entire property."
        },
        "status": "ACTIVE"
    },
    {
        "id": 2,
        "startDate": "2023-07-12",
        "endDate": "2023-07-13",
        "property": {
            "id": 4,
            "name": "Lakeside Manor"
        },
        "reason": {
            "id": 5,
            "description": "Bank holiday."
        },
        "status": "ACTIVE"
    }
]
```

## Cancel Block
### Path Variables
* **blockId (Required):** A numeric value.

```sh
curl --location --request DELETE 'http://localhost:8080/blocks/1'
```

```json
{
    "id": 1,
    "startDate": "2023-07-20",
    "endDate": "2023-07-28",
    "property": {
        "id": 4,
        "name": "Lakeside Manor"
    },
    "reason": {
        "id": 3,
        "description": "Renovation of the entire property."
    },
    "status": "CANCELLED"
}
```