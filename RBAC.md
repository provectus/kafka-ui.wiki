```
- name: "memelords"
  clusters:
    - local
    - dev
    - staging
    - prod
  subjects:
    - provider: oauth_google
      type: domain
      value: "memelord.lol"
    - provider: oauth_google
      type: user
      value: "dank@memelord.lol"

    - provider: oauth_github
      type: organization
      value: "memelords_team"
    - provider: oauth_github
      type: user
      value: "Haarolean"

    - provider: oauth_cognito
      type: user
      value: "username"

      # LDAP NOT IMPLEMENTED YET
    - provider: ldap
      type: group
      value: "ou=devs,dc=planetexpress,dc=com"
    - provider: ldap_ad
      type: user
      value: "cn=germanosin,dc=planetexpress,dc=com"

  permissions:
    - resource: clusterconfig
      # value not applicable for clusterconfig
      actions: [ "view", "edit" ] # can be with or without quotes

    - resource: topic
      value: ".*"
      actions: # can be a multiline list
        - VIEW
        - CREATE
        - EDIT
        - DELETE
        - ANALYSIS_VIEW
        - ANALYSIS_RUN
        - MESSAGES_READ
        - MESSAGES_PRODUCE
        - MESSAGES_DELETE

    - resource: consumer
      value: "\_confluent-ksql.*"
      actions: [ VIEW, DELETE, RESET_OFFSETS ]

    - resource: schema
      value: "blah.*"
      actions: [ VIEW, CREATE, DELETE, EDIT, MODIFY_GLOBAL_COMPATIBILITY ]

    - resource: connect
      value: "local"
      actions: [ view, edit, create ]
# connectors selector not implemented yet, use connects
#      selector:
#        connector:
#          name: ".*"
#          class: 'com.provectus.connectorName'

    - resource: ksql
      # value not applicable for ksql
      actions: [ execute ]

```