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
**Create Advertisement**
---
* **URL** `http://localhost:8080/api/ad-agent/advertisement`
* **Method:** `POST`
* **Headers:** `Authorization: <token>`
* **Body:**

        {
            "data": "image data",
            "advertisementText": "text of advertisement"
        }
* **Response:**

        {
        }
---
**Get All Advertisements of specific AdAgent
---
* **URL** `http://localhost:8080/api/ad-agent/advertisement`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Responce:**

        {
           
        }