**Login**
---
* **URL** `localhost:8080/mymanuals/api/login`
* **Method:** `PUT`
* **Headers:** `Content-Type: application/json`
* **Body:**
        
        {
            "username": "john3192",
            "password": "mymanuals"

        }

* **Success Response:**

        {
            "token": "asjb744839418hwbshbwdcsdm12df136f5g7126"
        }

* **Failure Response:**

        {
            "error": "invalid username and/or password"
        }
---
