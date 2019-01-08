## Company's APIs
---
**Log In**
---
* **URL** `http://localhost:8080/api/company/login`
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
* **URL** `http://localhost:8080/api/company/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Create a Representative**
---
* **URL** `http://localhost:8080/api/company/representative`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "name": "john",
            "username": "john31",
            "password": "mypassoword"
        }
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31"
        }
---
**Retrieve Representatives**
---
* **URL** `http://localhost:8080/api/company/representatives`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 23842834,
                "name": "john",
                "username": "john31"
            },
            ...
        ]
---
**Create a Service Provider**
---
* **URL** `http://localhost:8080/api/company/service-provider`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "name": "john",
            "username": "john31",
            "password": "mypassoword",
            "authorization": true,
            "email": "some email",
            "phone": 939272873  
        }
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31",
            "authorization": true,
            "email": "some email",
            "phone": 939272873  
        }
---
**Retrieve Service Providers**
---
* **URL** `http://localhost:8080/api/company/service-providers`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 123
                "name": "john",
                "username": "john31",
                "authorization": true,
                "email": "some email",
                "phone": 939272873  
            },
            ...
        ]
---
