## System Admin's APIs
---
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
---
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
* **URL** `http://localhost:8080/api/logout`
* **Method:** `GET`
* **Headers:** `Authentication: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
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
## Consumer's APIs
---
**Sign Up**
---
* **URL** `http://localhost:8080/api/consumer/signup`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
* **Body:**

        {
            "name": "john",
            "username": "john3192",
            "password": "mymanuals",
            "email": "some email"
        }
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31",
            "password": "mypassoword",
            "email": "some email",
            "subsription": false
        }
---
**Log In**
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
            "token": "some token"
        }
---
**Log Out**
---
* **URL** `http://localhost:8080/api/logout`
* **Method:** `GET`
* **Headers:** `Authentication: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Retrieve Profile**
---
* **URL** `http://localhost:8080/api/consumer/profile`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31",
            "password": "mypassoword",
            "email": "some email",
            "subscription": false
        }
---
**Subscribe/Unsubscribe**
---
* **URL** `http://localhost:8080/api/consumer/subscription`
* **Method:** `PUT`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "subscription": true
        }
* **Response:**

        {
            "id": 23842834,
            "name": "john",
            "username": "john31",
            "password": "mypassoword",
            "email": "some email",
            "subscription": true
        }
---
**Retrieve Interested Products**
---
* **URL** `http://localhost:8080/api/consumer/products`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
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
                    "url": "some url",
                    "rating": 2.4
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            }
        }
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
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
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
                    "url": "some url",
                    "rating": 2.4
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true
        }
---
**Retrieve Product by Id**
---
* **URL** `http://localhost:8080/api/product/{id}`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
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
                    "url": "some url",
                    "rating": 2.4
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": false
        }
---
**Rate a Manual**
---
* **URL** `http://localhost:8080/api/product/rating`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "manualId": 1,
            "rating": 5
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
                {
                    "id": 1,
                    "url": "some url"
                },
                ...
            ],
            "manuals": [
                {
                    "id": 1,
                    "description": "manual description"
                    "url": "some url",
                    "rating": 5
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true
        }
---
## Representative's APIs
---
**Log In**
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
            "token": "some token"
        }
---
**Log Out**
---
* **URL** `http://localhost:8080/api/logout`
* **Method:** `GET`
* **Headers:** `Authentication: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Create a Product**
---
* **URL** `http://localhost:8080/api/product`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage: {
                "data": "base64 data"
            },
            "secondaryImages": [
                {
                    "data": "base 64 data"
                },
                ...
            ],
            "manuals": [
                {
                    "description": "manual description",
                    "data": "base64 data"
                },
                ...
            ],
            "categoryId": 1
        }
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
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
                    "url": "some url",
                    "rating": 0
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            }
        }
---
**Delete Products' Image**
---
* **URL** `http://localhost:8080/api/product/image/{id}`
* **Method:** `DELETE`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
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
                    "url": "some url",
                    "rating": 2.4
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            }
        }
---
**Delete Product's Manual**
---
* **URL** `http://localhost:8080/api/product/manual/{id}`
* **Method:** `DELETE`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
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
                    "url": "some url",
                    "rating": 2.4
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            }
        }
---
**Retrieve Products with Selection**
---
* **URL** `http://localhost:8080/api/product/selection`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
             {
                "id": 1,
                "name": "Samsung 4K Smart TV",
                "model": "UE55F8000AFXZ",
                "primaryImage": {
                    "id": 22,
                    "url: "some url"
                },
                "secondaryImages": [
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
                        "url": "some url",
                        "rating": 2.4
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                },
                "selection": 3
             },
             ...
        ]
---
## Public APIs
---
**Retrieve Products by Category**
---
* **URL** `http://localhost:8080/api/product/category/{categoryId}`
* **Method:** `GET`
* **Response:**

        [
             {
                 "id": 1,
                 "name": "Samsung 4K Smart TV",
                 "model": "UE55F8000AFXZ",
                 "primaryImage": {
                     "id": 22,
                     "url: "some url"
                 },
                 "secondaryImages": [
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
                         "url": "some url",
                         "rating": 2.4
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
**Retrieve Product by Id**
---
* **URL** `http://localhost:8080/api/product/{id}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "name": "Samsung 4K Smart TV",
            "model": "UE55F8000AFXZ",
            "primaryImage": {
                "id": 22,
                "url: "some url"
            },
            "secondaryImages": [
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
                    "url": "some url",
                    "rating": 2.4
                },
                ...
            ],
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
                "primaryImage": {
                    "id": 22,
                    "url: "some url"
                },
                "secondaryImages": [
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
                        "url": "some url",
                        "rating": 2.4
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
**Retrieve 10 Latest Products**
---
* **URL** `http://localhost:8080/api/product/latest`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 1,
                "name": "Samsung 4K Smart TV",
                "model": "UE55F8000AFXZ",
                "primaryImage": {
                    "id": 22,
                    "url: "some url"
                },
                "secondaryImages": [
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
                        "url": "some url",
                        "rating": 2.4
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