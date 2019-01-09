## Ad Agent's APIs
---
**Log In**
---
* **URL** `http://localhost:8080/api/ad-agent/login`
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
* **URL** `http://localhost:8080/api/ad-agent/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Create an Advertisement**
---
* **URL** `http://localhost:8080/api/ad-agent/advertisement`
* **Method:** `POST`
* **Headers:** `Authorization: <token>`
* **Body:**

        {
            "image": {
                "data": "base 64 data"
            },
            "title": "some title"
        }
* **Response:**

        {
            "id": 122424,
            "imageUrl": "some url",
            "title": "some title",
            "views": 0
        }
---
**Retrieve Advertisements**
---
* **URL** `http://localhost:8080/api/ad-agent/advertisements`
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
        
