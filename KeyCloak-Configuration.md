## Running KeyCloak with Docker

You may easily run KeyCloak in a development environment using Docker with the following command: `docker run --name keycloak --publish 8081:8080 --hostname keycloak -e DB_VENDOR=h2 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=<admin_pass> jboss/keycloak`

## KeyCloak Configuration

Create an application within the desired realm with:

* Client Protocol: openid-connect
* Implicit Flow Enabled: Yes
* Access Type: confidential

## ToF Configuration

* auth.clientId = keycloak clientId
* auth.domain = <the publicly available url of the tof app>
* auth.scope = openid profile name nickname email
* auth.secret = keycloak app > credentials tab > "Secret"
* auth.issuer = \<keycloak url>/auth/realms/\<realm id>
* auth.userInfoUrl = \<keycloak url>/auth/realms/\<realm id>/protocol/openid-connect/userinfo

## Administrator role

An admin role can be assigned to users so that they are recognized as an administrative user.

Add the role to the client app:

1. Click "Clients" and select the app for ToF
2. Select the "Roles" tab
3. Click "Add Role"
4. The role name *must be* "admin"
5. Click "Save"