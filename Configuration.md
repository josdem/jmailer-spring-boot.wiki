In order to run the application you need to create an YAML file called application-DEVELOPMENT.yml in $HOME/.jmailer with the following structure:

```yml
email:
  username: user@email.com
  password: password
  template: message.ftl
  subject: Hello from Spring Boot!
  contact: joseluis.delacruz@gmail.com
  redirect: http://josdem.io/flyer/jmailer
spring:
  messages:
    basename: i18n/messages
```