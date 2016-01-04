# Accessible City REST API

* **GET /violations/:violation_id** : get violation details in JSON format
* **POST /violations** : add new violation in JSON format
* **PUT /violations/:violation_id** : update violation details
* **DELETE /violations/:violation_id** : delete violation

* **GET /violations/top** : get top violation details in JSON format
* **GET /violations/search/:keyword** : get violation search results as JSON array
* **GET /violations/nearby/:location** : get nearby violation details as JSON array

* **GET /violations/:violation_id/comments** : get comments of a violation as JSON array
* **POST /comments** : add new comment to a violation in JSON format

* **GET /violations/:violation_id/photos** : get photos of a violation as JSON array
* **POST /violations/:violation_id/photos** : add new photo to a violation

* **GET /users/:username** : get user details in JSON format
* **POST /users** : add new user
* **PUT /users/:username** : update user details
* **DELETE /users/:username** : delete user
* **POST /users/:username/:hashed_password** : login user

* **GET /statistics/:statistics_type** : get violation statistic in JSON format
