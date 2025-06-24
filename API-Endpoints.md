# GET `/api`  
**Description**: Checks the status of the API service.  
**Controller**: `Index->getStatus`  
**Function**: Returns a simple status response indicating the API is running.  

---

## PHP Implementation  
```php
/**
 * Returns the API status
 */
public function getStatus(\Base $base)
{
    JSON_response(['message' => 'API is running', 'status' => 'ok']);
}
```

---

## Response Format  
A successful request to `/api` will return a JSON response with the following structure:

```json
{
    "message": "API is running",
    "status": "ok"
}
```

---

## Notes  
- This endpoint is a **health check** and does not require authentication.  
- It serves as a basic example of how API responses are structured in the Atheja project.  

---

## Example Request  
**Method**: `GET`  
**URL**: `https://your-api-domain.com/api`  
**Headers**: None required  

**Sample Response**:  
```json
{
    "message": "API is running",
    "status": "ok"
}
```

# GET `/api/db/setup`  
**Description**: Sets up the database by first tearing it down and then initializing it.  
**Controller**: `Index->getDBsetup`  
**Function**: Executes database setup logic, returning a success or error response.  

---

## PHP Implementation  
```php
/**
 * Sets up the database by tearing it down and initializing it.
 */
public function getDBsetup(\Base $base)
{
    try {
        \Models\User::setdown();
    } catch (Exception $e) {
        JSON_response($e->getMessage(), $e->getMessage());
    }
    try {
        \Models\User::setup();
    } catch (Exception $e) {
        JSON_response($e->getMessage(), $e->getMessage());
    }
    JSON_response(true);
}
```

---

## Response Format  
A successful request to `/api/db/setup` will return a JSON response with the following structure:

### Success  
```json
{
    true
}
```

### Error  
```json
{
    // TODO
}
```

---

## Notes  
- This endpoint performs **database teardown** followed by **initialization**.  
- The code may have issues with the `JSON_response` function, as the second parameter is intended to be an `int` (HTTP status code) but is currently passed as a string (error message).  
- The response for success is a raw `true` value, which is not a standard JSON structure. Consider using a structured response like `{"result": true}` instead.  
- This endpoint requires **administrative privileges** (via API key authentication).  

---

## Example Request  
**Method**: `GET`  
**URL**: `https://your-api-domain.com/api/db/setup`  
**Headers**: `Authorization: <API_KEY>`  

**Sample Response (Success)**:  
```json
{
    true
}
```

**Sample Response (Error)**:  
```json
{
    // TODO
}
```