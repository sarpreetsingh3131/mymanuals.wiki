## Company's APIs

**Login**
---
* **URL** `localhost:8080/api/company/login`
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
**Create a Representative Account**
---
* **URL** `localhost:8080/api/company/{companyId}/representative`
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
**Retrieve a Representative**
---
* **URL** `localhost:8080/api/company/{companyId}/representative/{representativeId}`
* **Method:** `GET`
* **Headers:** `Authorization: asj5g7126`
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
* **URL** `localhost:8080/api/company/{companyId}/representative`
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
* **URL** `localhost:8080/api/consumer/signup`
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
* **URL** `localhost:8080/api/consumer/login`
* **Method:** `POST`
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