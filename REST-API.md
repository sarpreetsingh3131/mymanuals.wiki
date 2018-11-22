## Company's APIs

**Create a Company**
---
* **URL** `http://localhost:8080/api/company`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
* **Body:**
        
        {
            "name": "apple",
            "description": "electronic devices company"
            "username": "apple123",
            "password": "mypassword"
        }
* **Response:**
        
        {
            "id": "1738"
            "name": "apple",
            "description": "electronic devices company"
            "username": "apple123",
            "password": "mypassword"
        }
---
**Retrieve a Company**
---
* **URL** `http://localhost:8080/api/company/{companyId}`
* **Method:** `GET`
* **Headers:** `Content-Type: application/json`
* **Response:**
        
        {
            "id": "1738"
            "name": "apple",
            "description": "electronic devices company"
            "username": "apple123",
            "password": "mypassword"
        }
---
**Retrieve Companies**
---
* **URL** `http://localhost:8080/api/company/`
* **Method:** `GET`
* **Headers:** `Content-Type: application/json`
* **Response:**

        [
            {
                "id": "23842834"
                "name": "apple",
                "description": "electronic devices company"
                "username": "apple123",
                "password": "mypassword"
            },
            ...
        ]
---
**Login**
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
            "token": "asj5g7126"
        }
---
## Representative's API

**Create a Representative**
---
* **URL** `http://localhost:8080/api/representative`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: asj5g7126`
* **Body:**
        
        {
            "name": "john",
            "username": "john31",
            "password": "mypassoword"
        }
* **Response:**
        
        {
            "id": "23842834"
            "name": "john",
            "username": "john31",
            "password": "mypassoword"
        }
---
**Retrieve Representatives**
---
* **URL** `http://localhost:8080/api/representative`
* **Method:** `GET`
* **Headers:** `Authorization: asj5g7126`
* **Response:**

        [
            {
                "id": "23842834"
                "name": "john",
                "username": "john31",
                "password": "mypassoword"
            },
            ...
        ]
---
## Consumer's APIs

**Sign Up**
---
* **URL** `http://localhost:8080/api/consumer/signup`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
* **Body:**
        
        {
            "name": "john"
            "username": "john3192",
            "password": "mymanuals"
        }
* **Response:**
        
        {
            "id": "23842834"
            "name": "john",
            "username": "john31",
            "password": "mypassoword"
        }
---
**Login**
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
            "token": "asj5g7126"
        }