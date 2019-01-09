## System Admin's APIs
---
**Create a Company**
---
* **URL** `http://localhost:8080/api/system-admin/company`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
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
* **Headers:** `Content-Type: application/json`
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
**Retrieve a Category**
---
* **URL** `http://localhost:8080/api/system-admin/category/{categoryId}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "name": "phones"
        }
---
**Retrieve Categories**
---
* **URL** `http://localhost:8080/api/system-admin/categories`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 1,
                "name": "phones"
            },
            ...
        ]
---
**Create an Ad Agent**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agent`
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
**Retrieve Ad Agents**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agents`
* **Method:** `GET`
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
**Retrieve an Ad Agent**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agent/{id}`
* **Method:** `GET`
* **Response:**

        {
            "id": 23842834,
            "name": "apple",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
---
