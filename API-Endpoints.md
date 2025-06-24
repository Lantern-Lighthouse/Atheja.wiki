## GET `/api`  
**Description**: Checks the status of the API service.  
**Controller**: `Index->getStatus`  
**Function**: Returns a simple status response indicating the API is running.  

---

### PHP Implementation  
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

### Response Format  
A successful request to `/api` will return a JSON response with the following structure:

```json
{
    "message": "API is running",
    "status": "ok"
}
```

---

### Notes  
- This endpoint is a **health check** and does not require authentication.  
- It serves as a basic example of how API responses are structured in the Atheja project.  

---

### Example Request  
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