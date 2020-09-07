Welcome to the Kodokura wiki!

# Tools

Miro: https://miro.com/app/board/o9J_km80UbY=/

Trello: https://trello.com/b/1hsEUo1s/task-manager

Firebase console: https://console.firebase.google.com/

# Frontend

# Backend

## POST /users
### Request
#### Header
Content-Type: application/json

#### body(json)
| key | type | required |
| :--- | :--- | :--- |
| name | String | true |
| email | String | true |

ex:
```
{
	"name": "myNickname",
	"email": "myEmail@test.com"
}
```

### Response

#### Status
| status | type | 
| :--- | :--- | 
| 201 | CREATED |
| 500 | SERVER ERROR |

#### body(json)
| key | type | required |
| :--- | :--- | :--- |
| id | String | true |

ex:
```
{
	"id": "gwwEfewagewaDE"
}
```

## GET /users/:email
### Request
#### Header
Content-Type: application/json

#### Path Parameter
| key | type | required |
| :--- | :--- | :--- |
| email | String | true |

### Response
#### Status
| status | type | 
| :--- | :--- | 
| 200 | OK |
| 404 | NOT FOUND |

#### body(json)
| key | type | required | description |
| :--- | :--- | :--- |:--- |
| id | String | true | |
| name | String | true | |
| email | String | true | |
| status | String | true | default: ACTIVE |
| answers | Array of (TDB) | true | default: [] |
| avatar_url | String | true | default: "" |
| lang | String | true | default: en |
| friendlist | Array of (TDB) | true | default: [] |
| blocklist | Array of (TDB) | true | default: [] |

ex:
```
{
	"id": "gwwEfewagewaDE",
	"name": "myNickname",
	"email": "myEmail@test.com",
	"status": "ACTIVE",
	"answers": [],
	"avatar_url", "",
	"lang", "en",
	"friendlist": [],
	"blocklist": []
}
```

## PUT /users/:id
### Request
#### Header
Content-Type: application/json

#### Path Parameter
#### body(json)

Only the keys in the body will replace the existing values, and the other keys will remain the same.

| key | type | required | description |
| :--- | :--- | :--- |:--- |
| name | String | false | |
| email | String | false | |
| status | String | false |  |
| answers | Array of (TDB) | false |  |
| avatar_url | String | false |  |
| lang | String | false |  |
| friendlist | Array of (TDB) | false |  |
| blocklist | Array of (TDB) | false |  |

```
{
	"status": "INACTIVE"
}
```

### Response
#### Status
| status | type | 
| :--- | :--- | 
| 200 | OK |
| 404 | NOT FOUND |

#### body(json)
| key | type | required | description |
| :--- | :--- | :--- |:--- |
| id | String | true | |
| name | String | true | |
| email | String | true | |
| status | String | true | default: ACTIVE |
| answers | Array of (TDB) | true | default: [] |
| avatar_url | String | true | default: "" |
| lang | String | true | default: en |
| friendlist | Array of (TDB) | true | default: [] |
| blocklist | Array of (TDB) | true | default: [] |

ex:
```
{
	"id": "gwwEfewagewaDE",
	"name": "myNickname",
	"email": "myEmail@test.com",
	"status": "ACTIVE",
	"answers": [],
	"avatar_url", "",
	"lang", "en",
	"friendlist": [],
	"blocklist": []
}
```

## GET /users
### Request
#### Header
Content-Type: application/json

#### body(json)
| key | type | required |
| :--- | :--- | :--- |
| - | Array of (User) | true |

ex:
```
[
	{
		"id": "gwwEfewagewaDE",
		"name": "myNickname",
		"email": "myEmail@test.com",
		"status": "ACTIVE",
		"answers": [],
		"avatar_url", "",
		"lang", "en",
		"friendlist": [],
		"blocklist": []
	},
	{
		....
	},
	{
		....
	}
]
```

### Response
#### Status
| status | type |
| :--- | :--- | 
| 200 | OK |
| 404 | NOT FOUND |

## DELETE /users/:id
### Request
#### Path Parameter
| key | type | required |
| :--- | :--- | :--- |
| id | String | true |

### Response
#### Status
| status | type |
| :--- | :--- | 
| 200 | OK |
| 404 | NOT FOUND |

## POST /chatqueue

### Request
#### Header
Content-Type: application/json

#### body(json)
| key | type | required | description | 
| :--- | :--- | :--- | :--- |
| id | String | true | user id | 

ex:
```
{ "id": "fweagaweFDWEf" }
```

### Response

#### Status
| status | type | 
| :--- | :--- | 
| 201 | CREATED |
| 404 | NOT FOUND |
| 500 | SERVER ERROR |

#### body(json)
| key | type | required |
| :--- | :--- | :--- |
| message | String | true |

ex:
```
{ message: "success" }
```

## GET /chatqueue/:userId

TODO

### Request
#### Header
Content-Type: application/json

#### Path Parameter
| key | type | required |
| :--- | :--- | :--- |
| userId | String | true |

### Response
#### Status
| status | type | 
| :--- | :--- | 
| 200 | OK |
| 404 | NOT FOUND |

#### body(json)
| key | type | required | description |
| :--- | :--- | :--- |:--- |
| TBD | String | true | |

ex:
```
{
  "user1": {
    "answers": [
      true,
      false,
      false,
      false,
      false,
      true,
      false,
      true,
      false,
      false
    ],
    "lang": "en",
    "queueStatus": "Waiting",
    "friendlist": [
      "name1",
      "name2"
    ],
    "createdAt": 1599455496400,
    "status": "ACTIVE",
    "email": "email",
    "blocklist": [
      "name3"
    ],
    "id": "u6AcBJKCW0m7oj3nmMBO",
    "avatar_url": "avatar_url",
    "name": "name"
  },
  "user2": {
    "score": 7,
    "blocklist": [],
    "queueStatus": "Waiting",
    "name": "tomoyuki",
    "id": "as9Gnd6zEUe1vUtZrcmG",
    "friendlist": [],
    "avatar_url": "",
    "email": "tomoyuki@tomomail.com",
    "status": "ACTIVE",
    "lang": "en",
    "answers": [
      true,
      false,
      false,
      false,
      false,
      false,
      false,
      false,
      true,
      false
    ],
    "createdAt": 1599455539084
  }
}
```