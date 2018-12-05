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
            "images: [
                {
                    "data": "base64 data"
                },
                ...
            ],
            "manuals": [
                {
                    "description": "manual description",
                    "data": "base64 data"
                },
                ...
            ]
            "categoryId": 1
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "images": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description"m
                    "url": "some url"
                },
                ...
            ]
            "category": {
                "id": 1,
                "name": "tv"
            }
        }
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
                "images": [
                    {
                        "id": 1,
                        "url": "some url"
                    },
                    ...
                ],
                "manuals": [
                    {
                        "id": 1,
                        "description": "manual description"m
                        "url": "some url"
                    },
                    ...
                ]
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
            "images": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description"m
                    "url": "some url"
                },
                ...
            ]
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": false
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
                "images": [
                    {
                        "id": 1,
                        "url": "some url"
                    },
                    ...
                ],
                "manuals": [
                    {
                        "id": 1,
                        "description": "manual description"m
                        "url": "some url"
                    },
                    ...
                ]
                "category": {
                    "id": 1,
                    "name": "tv"
                }
            },
            ...
        ]
---
**Retrieve 10 Latest Products**
---
* **URL** `http://localhost:8080/api/product/latest`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 32,
                "name": "Philips 32PFS4132",
                "model": "32PFS4132",
                "category": {
                    "id": 6,
                    "name": "Tvs"
                },
                "images": [
                    {
                        "id": 1,
                        "url": "some url"
                    },
                    ...
                ],
                "manuals": [
                    {
                        "id": 1,
                        "description": "manual description"m
                        "url": "some url"
                    },
                    ...
                ]
            },
            ...
        ]

---
**Add/Remove Badge**
---
* **URL** `http://localhost:8080/api/product/badge`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**
        
        {
            "badge": true,
            "productId": 1
        }

        ("badge": true - means that consumer likes the product,
         "badge": false - means that consumer unlikes the product)

* **Response:**
       
        {
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "images: [
                {
                    "data": "base64 data"
                },
                ...
            ],
            "manuals": [
                {
                    "description": "manual description",
                    "data": "base64 data"
                },
                ...
            ]
            "categoryId": 1,
            "hasBadge": true
        }

---
**Delete image by image id**
---
* **URL** `http://localhost:8080/api/product/image/{id}`
* **Method:** `DELETE`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Response:**
    Updated product without the image
        [
            {
                "id": 32,
                "name": "Philips 32PFS4132",
                "model": "32PFS4132",
                "category": {
                    "id": 6,
                    "name": "Tvs"
                },
                "images": [
                    {
                        "id": 1,
                        "url": "some url"
                    },
                    ...
                ],
                "manuals": [
                    {
                        "id": 1,
                        "description": "manual description"m
                        "url": "some url"
                    },
                    ...
                ]
            },
            ...
        ]
---
**Delete manual by manual id**
---
* **URL** `http://localhost:8080/api/product/manual/{id}`
* **Method:** `DELETE`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Response:**
    Updated product without the manual
        [
            {
                "id": 32,
                "name": "Philips 32PFS4132",
                "model": "32PFS4132",
                "category": {
                    "id": 6,
                    "name": "Tvs"
                },
                "images": [
                    {
                        "id": 1,
                        "url": "some url"
                    },
                    ...
                ],
                "manuals": [
                    {
                        "id": 1,
                        "description": "manual description"m
                        "url": "some url"
                    },
                    ...
                ]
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