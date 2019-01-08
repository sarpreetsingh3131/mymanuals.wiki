

## Representative's APIs
---
**Log In**
---
* **URL** `http://localhost:8080/api/representative/login`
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
* **URL** `http://localhost:8080/api/representative/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Create a Product**
---
* **URL** `http://localhost:8080/api/representative/product`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage: {
                "data": "base64 data"
            },
            "secondaryImages": [
                {
                    "data": "base 64 data"
                },
                ...
            ],
            "manuals": [
                {
                    "description": "manual description",
                    "data": "base64 data"
                },
                ...
            ],
            "categoryId": 1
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
                    "rating": 0,
                    "views": 0
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 0

---
**Delete Products' Image**
---
* **URL** `http://localhost:8080/api/representative/product/image/{id}`
* **Method:** `DELETE`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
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
**Delete Product's Manual**
---
* **URL** `http://localhost:8080/api/representative/product/manual/{id}`
* **Method:** `DELETE`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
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
                    "views": 3,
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
**Retrieve Products with Selection**
---
* **URL** `http://localhost:8080/api/representative/products/selection`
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
                        "views": 3,
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                },
                "selection": 3,
                "views": 92
             },
             ...
        ]
---
**Update Service Provider Authorization**
---
* **URL** `http://localhost:8080/api/representative/service-provider/authorization`
* **Method:** `PUT`
* **Headers:** `Authorization: <token>`
* **Body:**

        {
            "serviceProviderId": 2,
            "authorization": true
        }
* **Response:**

        {
            "id": 2,
            "name": "some name",
            "username": "some username",
            "authorization": true
        }
---
**Send Email**
---
* **URL** `http://localhost:8080/api/representative/email`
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
**Retrieve Service Providers**
---
* **URL** `http://localhost:8080/api/representative/service-providers`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 123
                "name": "john",
                "username": "john31",
                "authorization": true
            },
            ...
        ]
---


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