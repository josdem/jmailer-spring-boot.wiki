In order to run the application you need to create an YAML file called application-DEVELOPMENT.yml in $HOME/.jmailer with the following structure:

```yml
email:
  username: contact@josdem.io
  password: s1st3mailer
  template: message.ftl
  subject: Hello from Spring Boot!
```