In order to run the application:
```
gradle -Dspring.config.location=$HOME/.jmailer/application-development.yml :web:bootRun
```

To run the tests:
```
gradle -Dspring.config.location=$HOME/.jmailer/application-development.yml :web:test
```
