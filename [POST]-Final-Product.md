## client <------> choleor-product
## Produce final product

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /product | send last request to server |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "user_id" : "qidkfksdk-dkfskwldl-alkaldfs-asjkd"
}
```

### 📧 Response Header
```
Content-Type: application/octet-stream
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 200,
    "data":{
             Video(Streaming으로 할지는 상황 봐서 결정)
            }
```

### 🤦 Access Failure (추후 보완)
```json
{
    "status": 400,
    "message": "Not found"
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "Internal sever error"
}
```

### 🤦 Database Error
```json
{
    "status": 600,
    "message": "Database insertion failed"
}
```