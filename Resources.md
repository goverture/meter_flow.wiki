# Resource management endpoints

## Register a resource
Example: register a resource limited to 2 requests per second.
```
curl -X POST -H "Content-Type: application/json" -d '{"name": "rate_limited_resource", "request_count": 2, "time_frame": 1}' http://localhost:8080/resources
```

## List all resources
```
curl -X GET -H "Content-Type: application/json" http://localhost:8080/resources
```

## Update a resource
```
curl -X PUT -H "Content-Type: application/json" -d '{"name": "rate_limited_resource", "request_count": 3, "time_frame": 1}' http://localhost:8080/resources
```

## Delete a resource
```
curl -X DELETE -H "Content-Type: application/json" -d '{"name": "rate_limited_resource"}' http://localhost:8080/resources
```