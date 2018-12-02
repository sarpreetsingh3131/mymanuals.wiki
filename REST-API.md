## Company's APIs

**Create a Company**
---
* **URL** `http://localhost:8080/api/company`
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
            "username": "apple123",
            "password": "mypassword"
        }
---
**Retrieve a Company**
---
* **URL** `http://localhost:8080/api/company/{companyId}`
* **Method:** `GET`
* **Response:**
        
        {
            "id": 1738,
            "name": "apple",
            "description": "electronic devices company",
            "username": "apple123",
            "password": "mypassword"
        }
---
**Retrieve Companies**
---
* **URL** `http://localhost:8080/api/company/`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 23842834,
                "name": "apple",
                "description": "electronic devices company",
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
            "username": "john31",
            "password": "mypassoword"
        }
---
**Retrieve Representatives**
---
* **URL** `http://localhost:8080/api/representative`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 23842834,
                "name": "john",
                "username": "john31",
                "password": "mypassoword"
            },
            ...
        ]
---
**Login**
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
            "token": "asj5g7126"
        }
---
## Consumer's APIs

**Sign Up**
---
* **URL** `http://localhost:8080/api/consumer/signup`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
* **Body:**
        
        {
            "name": "john",
            "username": "john3192",
            "password": "mymanuals"
        }
* **Response:**
        
        {
            "id": 23842834,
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
---
## Product's APIs

**Create a Product**
---
* **URL** `http://localhost:8080/api/product`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**
        
        {
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "categoryId": 1
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "category": {
                "id": 1,
                "name": "tv"
            }
        }
---

*NOTE:* After this, you have to send a new request to save the products's images and/or manuals.

---
**Retrieve Products By Category**
---
* **URL** `http://localhost:8080/api/product/category/{categoryId}`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 1,
                "name": "Samsung 4K Smart TV",
                "model": "UE55F8000AFXZ",
                "category": {
                    "id": 1,
                    "name": "tv"
                }
            },
            ...
        ]
---

**Retrieve Product By Id**
---
* **URL** `http://localhost:8080/api/product/{id}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "category": {
                "id": 1,
                "name": "tv"
            }
        }
---

**Search Products**
---
* **URL** `http://localhost:8080/api/product?search=<query>`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 1,
                "name": "Samsung 4K Smart TV",
                "model": "UE55F8000AFXZ",
                "category": {
                    "id": 1,
                    "name": "tv"
                }
            },
            ...
        ]
---
## Image's APIs

**Create an Image**
---
* **URL** `http://localhost:8080/api/image`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**
        
        {
            "data": "base64 data",
            "productId": 1
        }
* **Response:**
        
        {
            "id": 1,
            "url": "some url"
        }
---
**Retrieve Images By Product Id**
---
* **URL** `http://localhost:8080/api/image/product{productId}`
* **Method:** `GET`
* **Response:**
        
        [
            {
                "id": 1,
                "url": "some url"
            },
            ...
        ]
---
## Manuals's APIs

**Create a Manual**
---
* **URL** `http://localhost:8080/api/manual`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**
        
        {
            "data": "base64 data",
            "description": "manual description",
            "productId": 1
        }
* **Response:**
        
        {
            "id": 1,
            "url": "some url"
        }
---
**Retrieve Manuals By Product Id**
---
* **URL** `http://localhost:8080/api/manual/product{productId}`
* **Method:** `GET`
* **Response:**
        
        [
            {
                "id": 1,
                "description": "some description",
                "url": "some url"
            },
            ...
        ]
---
## Category's APIs

**Create a Category**
---
* **URL** `http://localhost:8080/api/category`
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
* **URL** `http://localhost:8080/api/category/{categoryId}`
* **Method:** `GET`
* **Response:**
        
        {
            "id": 1,
            "name": "phones"
        }
---
**Retrieve Categories**
---
* **URL** `http://localhost:8080/api/category`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 1,
                "name": "phones"
            },
            ...
        ]