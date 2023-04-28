In order to run the application:
```
gradle -Dtoken=userToken -Dspring.config.location=$HOME/.jmailer/application-development.yml :web:bootRun
```

To run the tests:
```
gradle -Dtoken=userToken -Dspring.config.location=$HOME/.jmailer/application-development.yml jacocoTestReport :services:test
gradle -Dtoken=userToken -Dspring.config.location=$HOME/.jmailer/application-development.yml jacocoTestReport :web:test
```
