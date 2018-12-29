## System Admin's APIs
---
**Create a Company**
---
* **URL** `http://localhost:8080/api/system-admin/company`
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
            "username": "apple123"
        }
---
**Retrieve a Company**
---
* **URL** `http://localhost:8080/api/system-admin/company/{companyId}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1738,
            "name": "apple",
            "description": "electronic devices company",
            "username": "apple123"
        }
---
**Retrieve Companies**
---
* **URL** `http://localhost:8080/api/system-admin/companies`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 23842834,
                "name": "apple",
                "description": "electronic devices company",
                "username": "apple123"
            },
            ...
        ]
---
**Create a Category**
---
* **URL** `http://localhost:8080/api/system-admin/category`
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
* **URL** `http://localhost:8080/api/system-admin/category/{categoryId}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "name": "phones"
        }
---
**Retrieve Categories**
---
* **URL** `http://localhost:8080/api/system-admin/categories`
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
**Create an Ad Agent**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agent`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`
* **Body:**

        {
            "name": "some name",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
* **Response:**

        {
            "id": 1323
            "name": "some name",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
---
**Retrieve Ad Agents**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agents`
* **Method:** `GET`
* **Response:**

        [
            {
                "id": 23842834,
                "name": "apple",
                "username": "some username",
                "password": "some password",
                "email": "some email"
            },
            ...
        ]
---
**Retrieve an Ad Agent**
---
* **URL** `http://localhost:8080/api/system-admin/ad-agent/{id}`
* **Method:** `GET`
* **Response:**

        {
            "id": 23842834,
            "name": "apple",
            "username": "some username",
            "password": "some password",
            "email": "some email"
        }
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
            "username": "john31"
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
* **URL** `http://localhost:8080/api/consumer/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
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
            "username": "john31"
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
                        "description": "manual description",
                        "url": "some url",
                        "rating": 2.4,
                        "views": 4
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                },
                "views": 92
            },
            ...
        ]
---
**Add/Remove Badge**
---
* **URL** `http://localhost:8080/api/consumer/product/badge`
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 4,
                     "notes": [
                         "id": 1,
                         "note": "some note"
                     ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true,
            "views": 92
        }
---
**Retrieve Product by Id**
---
* **URL** `http://localhost:8080/api/consumer/product/{id}`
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 5,
                    "notes": [
                        "id": 1,
                        "note": "some note"
                    ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": false,
            "views": 92
        }
---
**Rate a Manual**
---
* **URL** `http://localhost:8080/api/consumer/product/manual/rating`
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 5,
                    "views": 5,
                    "notes": [
                        "id": 1,
                        "note": "some note"
                    ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true,
            "views": 92
        }
---
**Add Note on a Manual**
---
* **URL** `http://localhost:8080/api/consumer/product/manual/note`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json, Authorization: <token>`
* **Body:**

        {
            "manualId": 1,
            "note": "some note"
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 5,
                    "views": 5,
                    "notes": [
                        "id": 1,
                        "note": "some note"
                    ],
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "hasBadge": true,
            "views": 92
        }
---
**Retrieve Service Providers**
---
* **URL** `http://localhost:8080/api/consumer/service-providers`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "name": "some name",
                "email": "some email",
                "phone": 13242434,
                "company": "some company name"
            },
            ...
        ]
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
* **URL** `http://localhost:8080/api/representative/logout`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        {
            "message": "Logged out successfully"
        }
---
**Create a Product**
---
* **URL** `http://localhost:8080/api/representative/product`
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 0,
                    "views": 0
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 0

---
**Delete Products' Image**
---
* **URL** `http://localhost:8080/api/representative/product/image/{id}`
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 4,
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 92
        }
---
**Delete Product's Manual**
---
* **URL** `http://localhost:8080/api/representative/product/manual/{id}`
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 3,
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 92
        }
---
**Retrieve Products with Selection**
---
* **URL** `http://localhost:8080/api/representative/products/selection`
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
                        "description": "manual description",
                        "url": "some url",
                        "rating": 2.4,
                        "views": 3,
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                },
                "selection": 3,
                "views": 92
             },
             ...
        ]
---
**Update Service Provider Authorization**
---
* **URL** `http://localhost:8080/api/representative/service-provider/authorization`
* **Method:** `PUT`
* **Headers:** `Authorization: <token>`
* **Body:**

        {
            "serviceProviderId": 2,
            "authorization": true
        }
* **Response:**

        {
            "id": 2,
            "name": "some name",
            "username": "some username",
            "authorization": true
        }
---
**Send Email**
---
* **URL** `http://localhost:8080/api/representative/email`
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
**Retrieve Service Providers**
---
* **URL** `http://localhost:8080/api/representative/service-providers`
* **Method:** `GET`
* **Headers:** `Authorization: <token>`
* **Response:**

        [
            {
                "id": 123
                "name": "john",
                "username": "john31",
                "authorization": true
            },
            ...
        ]
---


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


## Public APIs
---
**Retrieve Products by Category**
---
* **URL** `http://localhost:8080/api/public/products/category/{categoryId}`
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
                         "description": "manual description",
                         "url": "some url",
                         "rating": 2.4,
                         "views": 2
                     },
                     ...
                 ],
                 "category": {
                     "id": 1,
                     "name": "tv"
                 },
                 "views": 92
             },
             ...
        ]
---
**Retrieve Product by Id**
---
* **URL** `http://localhost:8080/api/public/product/{id}`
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
                    "description": "manual description",
                    "url": "some url",
                    "rating": 2.4,
                    "views": 23
                },
                ...
            ],
            "category": {
                "id": 1,
                "name": "tv"
            },
            "views": 92
        }
---
**Search Products**
---
* **URL** `http://localhost:8080/api/public/products?search=<query>`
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
                        "description": "manual description",
                        "url": "some url",
                        "rating": 2.4,
                        "views": 2
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                },
                "views": 92
            },
            ...
        ]
---
**Retrieve 10 Latest Products**
---
* **URL** `http://localhost:8080/api/public/products/latest`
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
                        "description": "manual description",
                        "url": "some url",
                        "rating": 2.4,
                        "views": 2
                    },
                    ...
                ],
                "category": {
                    "id": 1,
                    "name": "tv"
                },
                "views": 92
            },
            ...
        ]
---
**Update Manual Views**
---
* **URL** `http://localhost:8080/api/public/product/manual/view/{manualId}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "description": "manual description"m
            "url": "some url",
            "rating": 2.4,
            "views": 2
        }
---