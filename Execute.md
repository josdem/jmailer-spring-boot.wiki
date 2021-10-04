### To execute using curl

```bash
curl -H "Content-Type: application/json" -X POST -d '{"name":"josdem","email":"joseluis.delacruz@gmail.com","message":"message","template":"message.ftl","token":"userToken"}' 'http://localhost:8080/emailer/message'
```