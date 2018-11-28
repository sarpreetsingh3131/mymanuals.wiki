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
            "id": "1738",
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
            "id": "1738",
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
                "id": "23842834",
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
            "id": "23842834",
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
                "id": "23842834",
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
            "id": "23842834",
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
            "images": [
                {
                    "name": "image name",
                    "type": "jpeg",
                    "data": "image data"
                },
                ...
            ],
            "manuals": [
                {
                    "name": "manual name",
                    "type": "pdf",
                    "data": "pdf data"
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "Smart TV"
            }
        }
* **Response:**
        
        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "images": [
                {
                    "id": 2,
                    "name": "image name",
                    "type": "jpeg",
                    "data": "image data"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 3,
                    "name": "manual name",
                    "type": "pdf",
                    "data": "pdf data"
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "Smart TV"
            }
        }
---
**Retrieve Products By Category**
---
* **URL** `http://localhost:8080/api/product?categoryId=<categoryId>`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 1,
                "name": "Samsung 4K Smart TV",
                "model": "UE55F8000AFXZ",
                "images": [
                    {
                        "id": 1,
                        "name": "image name",
                        "type": "jpg",
                        "data": "image data"
                    },
                    ...
                ],
                "manuals": [
                    {
                        "id": 1,
                        "name": "manual name",
                        "type": "pdf",
                        "data": "pdf data"  
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                }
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
            "id": "1",
            "name": "phones"
        }
---
**Retrieve a Category**
---
* **URL** `http://localhost:8080/api/category/{categoryId}`
* **Method:** `GET`
* **Response:**
        
        {
            "id": "1",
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
                "id": "1",
                "name": "phones"
            },
            ...
        ]