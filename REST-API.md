




## Service Provider APIs
---
**Log In**
---
* **URL** `http://localhost:8080/api/service-provider/login`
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
* **URL** `http://localhost:8080/api/service-provider/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Send Email**
---
* **URL** `http://localhost:8080/api/service-provider/email`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Response:**
* **Body:**

        {
            "subject": "the email subject",
            "body": "the content of the email"
        }
* **Response:**

        {
            "message": "Sent successfully"
        }
---
**Update Email and Phone**
---
* **URL** `http://localhost:8080/api/service-provider`
* **Method:** `PUT`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Response:**
* **Body:**

        {
            "email": "some email",
            "phone": 122434233
        }
* **Response:**

        {
            "id": "some id",
            "name": "some name",
            "username": "some username",
            "authorization": true,
            "email": "some email",
            "phone": 122434233
        }
---


## Public APIs
---
**Retrieve Products by Category**
---
* **URL** `http://localhost:8080/api/public/products/category/{categoryId}`
* **Method:** `GET`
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
                         "views": 2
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
**Retrieve Product by Id**
---
* **URL** `http://localhost:8080/api/public/product/{id}`
* **Method:** `GET`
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
                    "views": 23
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 92
        }
---
**Search Products**
---
* **URL** `http://localhost:8080/api/public/products?search=<query>`
* **Method:** `GET`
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
                        "views": 2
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
**Retrieve 10 Latest Products**
---
* **URL** `http://localhost:8080/api/public/products/latest`
* **Method:** `GET`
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
                        "views": 2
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
**Update Manual Views**
---
* **URL** `http://localhost:8080/api/public/product/manual/view/{manualId}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "description": "manual description"m
            "url": "some url",
            "rating": 2.4,
            "views": 2
        }
---