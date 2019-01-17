## System Admin's APIs
---
**Create a Company**
---
* **URL** `http://localhost:8080/api/system-admin/company`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "name": "apple",
            "description": "electronic devices company",
            "username": "apple123",
            "password": "mypassword"
        }
* **Response:**

        {
            "id": 1738,
            "name": "apple",
            "description": "electronic devices company",
            "username": "apple123"
        }
---
**Retrieve a Company**
---
* **URL** `http://localhost:8080/api/system-admin/company/{companyId}`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "id": 1738,
            "name": "apple",
            "description": "electronic devices company",
            "username": "apple123"
        }
---
**Retrieve Companies**
---
* **URL** `http://localhost:8080/api/system-admin/companies`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 23842834,
                "name": "apple",
                "description": "electronic devices company",
                "username": "apple123"
            },
            ...
        ]
---
**Create a Category**
---
* **URL** `http://localhost:8080/api/system-admin/category`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "name": "phones"
        }
* **Response:**

        {
            "id": 1,
            "name": "phones"
        }
---
**Create an Ad Agent**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agent`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "name": "some name",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
* **Response:**

        {
            "id": 1323
            "name": "some name",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
---
**Retrieve an Ad Agent**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agent/{id}`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "id": 23842834,
            "name": "apple",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
---
**Retrieve Ad Agents**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agents`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 23842834,
                "name": "apple",
                "username": "some username",
                "password": "some password",
                "email": "some email"
            },
            ...
        ]
---
**Create a System Admin**
---
* **URL** `http://localhost:8080/api/system-admin`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
* **Body:**

        {
            "name": "some name",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
* **Response:**

        {
            "id": 1323
            "name": "some name",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
---
**Log In**
---
* **URL** `http://localhost:8080/api/system-admin/login`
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
* **URL** `http://localhost:8080/api/system-admin/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Count Companies and Products**
---
* **URL** `http://localhost:8080/api/system-admin/count/companies-products`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "companies": 12
            "products": 200
        }
---
**Retrieve All Advertisements**
---
* **URL** `http://localhost:8080/api/system-admin/advertisements`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**
  
        [
            {
                "id": 122424,
                "imageUrl": "some url",
                "title": "some title",
                "views": 0
            },
            ...
        ]
----
**Create Featured Product**
---
* **URL** `http://localhost:8080/api/system-admin/featured-product/{id}`
* **Method:** `POST`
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
                    "views": 2
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 92
        }
----
**Retrieve Featured Product**
---
* **URL** `http://localhost:8080/api/system-admin/featured-product`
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
                    "views": 2
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 92
        }
----
**Retrieve All Products**
---
* **URL** `http://localhost:8080/api/system-admin/products`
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