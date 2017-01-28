In order to run the application you need to create an YAML file called application-development.yml in $HOME/.jmailer with the following structure:

```yml
email:
  username: contact@josdem.io
  password: s1st3mailer
  template: message.ftl
  subject: Hello from Spring Boot!
  contact: joseluis.delacruz@gmail.com
  redirect: http://josdem.io/flyer/jmailer
spring:
  messages:
    basename: i18n/message
  activemq:
    packages:
      trusted: com.jos.dem.jmailer
```