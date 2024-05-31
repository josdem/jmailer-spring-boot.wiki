### To execute using curl

```bash
curl -H "Content-Type: application/json" -X POST -d '{"name":"josdem","email":"contact@josdem.io","message":"Hello from command line!","template":"message.ftl","token":"userToken"}' 'http://localhost:8080/emailer/message'
```