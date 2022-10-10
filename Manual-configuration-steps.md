Configure the account provider:
1. create a new LDAP domain on ns8
1. Add an new Domain: Domains --> right click -->  Add domain
  * ID: `NethServer`
  * Description: `NethServer`
  * Authentication: LDAP (NethServer)
    * Enabled
    * Users automatic creation
    * Server --> Host: same as NS8
    * Server --> Secure connection: No
    * Server --> Admin DN: `Bind DN`
    * Server --> Password: `Login Bind password`
    * Login --> Base DN (login): `Base DN`
    * Users --> ID field name: `uid`
    * Users --> Firstname field name: `givenName`
    * Users --> Lastname field name: `sn`
    * Users --> DisplayName field name: `gecos`

Configure Mail server:

1. Create a new mail domain
1. Get SMTP and IMAP configuration from the Mail module:
   eg. `HGETALL  module/mail1/srv/tcp/imap` and `HGETALL  module/mail1/srv/tcp/submission`
1. Set the SMTP host,  Properties (system) --> Service: com.sonicle.webtop.core, Key: smtp.host
1. Set the IMAP host,  Properties (system) --> Service: com.sonicle.webtop.mail, Key: default.host
1. Get the `vmail` credential eg. `api-cli run module/mail1/reveal-master-credentials`
1. Set `vmail` password,  Properties (system) --> Service: com.sonicle.webtop.mail --> Key: nethtop.vmail.secret