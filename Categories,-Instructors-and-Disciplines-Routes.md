# Categories

## List all the categories

`GET` request to `/categories` sending a header `Authorization` with the `Bearer TOKEN` format

The server will respond with an array

```
[
  {
    "id": 1,
    "name": "P1"
  },
  {
    "id": 2,
    "name": "P2"
  },
  {
    "id": 3,
    "name": "P3"
  },
  {
    "id": 4,
    "name": "P4"
  },
  {
    "id": 5,
    "name": "P5"
  }
]
```

# Disciplines

## List all the disciplines

`GET` request to `/disciplines` sending a header `Authorization` with the `Bearer TOKEN` format

The server will respond with an array

```
[
  {
    "id": 1,
    "name": "Front-end com interfaces estáticas"
  },
  {
    "id": 2,
    "name": "Front-end com interfaces dinâmicas"
  },
  {
    "id": 3,
    "name": "Single-Page Applications"
  },
  {
    "id": 4,
    "name": "Back-end, APIs e Banco de Dados NoSQL"
  },
  {
    "id": 5,
    "name": "Banco de Dados SQL"
  },
]
```

# Instructors

## List the instructors for a discipline

`GET` request to `/instructors/ID` sending a header `Authorization` with the `Bearer TOKEN` format and replacing `ID` with the id of the discipline

The server will respond with an array

```
[
  {
    "id": 5,
    "name": "Pedrão"
  },
  {
    "id": 4,
    "name": "Dina"
  }
]
```
