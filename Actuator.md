## Health endpoint

https://jmailer.josdem.io/actuator/health

Expected output:

```json
{
  "status": "UP"
}
```

## Info endpoint

https://jmailer.josdem.io/actuator/info

Expected output:

```json
{
  "build": {
    "artifact": "web",
    "name": "web",
    "time": "2025-01-07T11:31:35.352Z",
    "version": "1.1.6",
    "group": "com.josdem.jmailer"
  }
}
```

where:
- `${time}` is the building time
- `${version}` is the deployed version

