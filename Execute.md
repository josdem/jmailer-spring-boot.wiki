### To execute using curl

```bash
curl -H "Content-Type: application/json" -X POST -d '{"name":"josdem","email":"joseluis.delacruz@gmail.com","message":"Hello from command line!","template":"message.ftl","token":"userToken"}' 'http://localhost:8080/emailer/message'
```