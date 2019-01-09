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
**Retrieve Profile**
---
* **URL** `http://localhost:8080/api/service-provider/profile`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**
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