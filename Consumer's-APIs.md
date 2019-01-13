## Consumer's APIs
---
**Sign Up**
---
* **URL** `http://localhost:8080/api/consumer/signup`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
* **Body:**

        {
            "name": "john",
            "username": "john3192",
            "password": "mymanuals",
            "email": "some email"
        }
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31"
            "email": "some email",
            "subsription": false
        }
---
**Log In**
---
* **URL** `http://localhost:8080/api/consumer/login`
* **Method:** `PUT`
* **Headers:** `Content-Type: application/json`
* **Body:**

        {
            "username": "john3192",
            "password": "mymanuals"
        }
* **Response:**

        {
            "token": "some token"
        }
---
**Log Out**
---
* **URL** `http://localhost:8080/api/consumer/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Retrieve Profile**
---
* **URL** `http://localhost:8080/api/consumer/profile`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31"
            "email": "some email",
            "subscription": false
        }
---
**Subscribe/Unsubscribe**
---
* **URL** `http://localhost:8080/api/consumer/subscription`
* **Method:** `PUT`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "subscription": true
        }
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31",
            "email": "some email",
            "subscription": true
        }
---
**Retrieve Interested Products**
---
* **URL** `http://localhost:8080/api/consumer/products`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 1,
                "name": "Samsung 4K Smart TV",
                "model": "UE55F8000AFXZ",
                "primaryImage": {
                    "id": 22,
                    "url: "some url"
                },
                "secondaryImages": [
                    {
                        "id": 1,
                        "url": "some url"
                    },
                    ...
                ],
                "manuals": [
                    {
                        "id": 1,
                        "description": "manual description",
                        "url": "some url",
                        "rating": 2.4,
                        "views": 4
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                },
                "views": 92
            },
            ...
        ]
---
**Add/Remove Badge**
---
* **URL** `http://localhost:8080/api/consumer/product/badge`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "badge": true,
            "productId": 1
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 4,
                     "notes": [
                         "id": 1,
                         "note": "some note"
                     ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true,
            "views": 92,
            "comments": [
                {
                    "id": 1313,
                    "text": "some text",
                    "consumerName": "some name"
                 },
                 ...
            ]
        }
---
**Retrieve Product by Id**
---
* **URL** `http://localhost:8080/api/consumer/product/{id}`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 5,
                    "notes": [
                        "id": 1,
                        "note": "some note"
                    ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": false,
            "views": 92,
            "comments": [
                {
                    "id": 1313,
                    "text": "some text",
                    "consumerName": "some name"
                 },
                 ...
            ]
        }
---
**Rate a Manual**
---
* **URL** `http://localhost:8080/api/consumer/product/manual/rating`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "manualId": 1,
            "rating": 5
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description",
                    "url": "some url",
                    "rating": 5,
                    "views": 5,
                    "notes": [
                        "id": 1,
                        "note": "some note"
                    ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true,
            "views": 92,
            "comments": [
                {
                    "id": 1313,
                    "text": "some text",
                    "consumerName": "some name"
                 },
                 ...
            ]
        }
---
**Add Note on a Manual**
---
* **URL** `http://localhost:8080/api/consumer/product/manual/note`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "manualId": 1,
            "note": "some note"
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description",
                    "url": "some url",
                    "rating": 5,
                    "views": 5,
                    "notes": [
                        "id": 1,
                        "note": "some note"
                    ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true,
            "views": 92,
            "comments": [
                {
                    "id": 1313,
                    "text": "some text",
                    "consumerName": "some name"
                 },
                 ...
            ]
        }
---
**Retrieve Service Providers**
---
* **URL** `http://localhost:8080/api/consumer/product/{id}/service-providers`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 121323,
                "name": "some name",
                "email": "some email",
                "phone": 13242434,
                "company": "some company name"
            },
            ...
        ]
---
**Create a Comment**
---
* **URL** `http://localhost:8080/api/consumer/product/comment`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "text": "comment text",
            "productId: 1241
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 4,
                     "notes": [
                         "id": 1,
                         "note": "some note"
                     ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true,
            "views": 92,
            "comments": [
                {
                    "id": 1313,
                    "text": "some text",
                    "consumerName": "some name"
                 },
                 ...
            ]
        }
---
