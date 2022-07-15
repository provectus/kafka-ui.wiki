### Basic (username password) authentication

Add these env. properties:
```
      AUTH_TYPE: "LOGIN_FORM"
      SPRING_SECURITY_USER_NAME: admin
      SPRING_SECURITY_USER_PASSWORD: pass
```

### Role based access control (authorization)

[#753](https://github.com/provectus/kafka-ui/issues/753) (WIP)

### OAuth 2

See [this](https://github.com/provectus/kafka-ui/blob/master/documentation/guides/SSO.md) guide.

### LDAP

See [this](https://github.com/provectus/kafka-ui/blob/master/documentation/compose/auth-ldap.yaml#L29) example.

### Active Directory (LDAP) 

See [this](https://github.com/provectus/kafka-ui/blob/master/documentation/compose/auth-ldap.yaml#L29) example.

### SAML

Planned, see [#478](https://github.com/provectus/kafka-ui/issues/478)

### Required ACL/MSK permissions

ACL:
todo

MSK:
```
      "kafka-cluster:Connect",
      "kafka-cluster:Describe*",
      "kafka-cluster:CreateTopic",
      "kafka-cluster:AlterGroup",
      "kafka-cluster:ReadData"
```