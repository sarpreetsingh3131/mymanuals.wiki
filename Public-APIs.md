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

        {
            "featuredProduct":  {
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
            "products": [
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
       }
---
**Update Manual Views**
---
* **URL** `http://localhost:8080/api/public/product/manual/view/{manualId}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "description": "manual description",
            "url": "some url",
            "rating": 2.4,
            "views": 2
        }
---
**Retrieve Random Advertisement**
---
* **URL** `http://localhost:8080/api/public/advertisement`
* **Method:** `GET`
* **Response:**

        {
            "id": 122324,
            "imageUrl": "some imageUrl",
            "title": "some title",
            "views": 2
        }
---
---
**Retrieve a Category**
---
* **URL** `http://localhost:8080/api/public/category/{categoryId}`
* **Method:** `GET`
* **Response:**

        {
            "id": 1,
            "name": "phones"
        }
---
**Retrieve Categories**
---
* **URL** `http://localhost:8080/api/public/categories`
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