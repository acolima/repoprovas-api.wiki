# Tests

## List all the tests sorted by instructors

`GET` request to `/tests/instructors` sending a header `Authorization` with the `Bearer TOKEN` format

The server will respond with an array

```
[
  {
    "instructorId": 1,
    "instructorName": "Dina",
    "categories": [
      {
        "id": 1,
        "name": "P1",
        "tests": [
          {
            "id": 1,
            "name": "Instagram React",
            "pdfUrl": "https://bootcampra.notion.site/Projeto-07-Instagram-React-3052070fc044477ba56bf589fa837412",
            "views": 43,
            "teachersDisciplines": {
              "disciplines": {
                "name": "Single-Page Applications"
              }
            }
          },
          {
            "id": 2,
            "name": "DrivenEats",
            "pdfUrl": "https://bootcampra.notion.site/Projeto-03-DrivenEats-60a22f16a90841f9bdc25886cef74c13",
            "views": 13,
            "teachersDisciplines": {
              "disciplines": {
                "name": "Front-end com interfaces dinâmicas"
              }
            }
          },
        ]
      },
      {
        "id": 2,
        "name": "P2",
        "tests": [
          {
            "id": 3,
            "name": "Instagram",
            "pdfUrl": "https://bootcampra.notion.site/Projeto-02-Instagram-7ea42493423e4f67a117accaa3e94228",
            "views": 2,
            "teachersDisciplines": {
              "disciplines": {
                "name": "Front-end com interfaces estáticas"
              }
            }
          },
        ],
      },
    ],
  },
  {
    "instructorId": 2,
    "instructorName": "Pedrão",
    "categories": [
      {
        "id": 3,
        "name": "P3",
        "tests": [
          {
            "id": 4,
            "name": "Repoprovas",
            "pdfUrl": "https://bootcampra.notion.site/Projeto-18-RepoProvas-a091ca4b655149d0b18befa0a7cd3323",
            "views": 1,
            "teachersDisciplines": {
              "disciplines": {
                "name": "Front-end com interfaces estáticas"
              }
            }
          }
        ]
      },
    ]
  },
]
```

## List all the tests sorted by terms

`GET` request to `/tests/terms` sending a header `Authorization` with the `Bearer TOKEN` format

The server will respond with an array

```
[
  {
    "termId": 1,
    "termName": 1,
    "disciplines": [
      {
        "disciplineId": 1,
        "disciplineName": "Front-end com interfaces estáticas",
        "tests": [
          {
            "id": 1,
            "name": "P1",
            "tests": [
              {
                "id": 115,
                "name": "Globo.com",
                "pdfUrl": "https://bootcampra.notion.site/Projeto-01-Globo-com-3cbb21447e9c4cebaca7f8ace22da178",
                "views": 14,
                "teachersDisciplines": {
                  "teachers": {
                    "name": "Dina"
                  }
                }
              }
            ]
          },
          {
            "id": 3,
            "name": "P3",
            "tests": [
              {
                "id": 148,
                "name": "Repoprovas",
                "pdfUrl": "https://bootcampra.notion.site/Projeto-18-RepoProvas-a091ca4b655149d0b18befa0a7cd3323",
                "views": 1,
                "teachersDisciplines": {
                  "teachers": {
                    "name": "Pedrão"
                  }
                }
              }
            ]
          },
        ]
      },
      {
        "disciplineId": 7,
        "disciplineName": "Autodidatismo",
        "tests": [
          {
            "id": 1,
            "name": "P1",
            "tests": [
              {
                "id": 132,
                "name": "Apredendo a Aprender",
                "pdfUrl": "https://bootcampra.notion.site/Quarta-27-10-Aprendendo-a-aprender-0bd557d33dc04a6baf4e38469a2db0fa",
                "views": 0,
                "teachersDisciplines": {
                  "teachers": {
                    "name": "Bruna"
                  }
                }
              }
            ]
          },
        ]
      }
    ]
  },
  {
    "termId": 2,
    "termName": 2,
    "disciplines": [
      {
        "disciplineId": 2,
        "disciplineName": "Front-end com interfaces dinâmicas",
        "tests": [
          {
            "id": 1,
            "name": "P1",
            "tests": [
              {
                "id": 117,
                "name": "DrivenEats",
                "pdfUrl": "https://bootcampra.notion.site/Projeto-03-DrivenEats-60a22f16a90841f9bdc25886cef74c13",
                "views": 13,
                "teachersDisciplines": {
                  "teachers": {
                    "name": "Dina"
                  }
                }
              }
            ]
          },
        ]
      },
    ]
  },
]
```

## Add a new test

`POST` request to `/tests/create` sending a header `Authorization` with the `Bearer TOKEN` format

## Increment the number of views of a test

`PATCH` request to `/tests/ID/views` sending a header `Authorization` with the `Bearer TOKEN` format and replacing `ID` with the id of the test that will be updated
