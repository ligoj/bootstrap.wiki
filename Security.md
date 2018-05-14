There are 2 security levels:
* Static security based Spring-Security, and defining a simple Role Based Access Control. Pattern based URL are statics and cannot be easily changed at runtime. This security is the first firewall.
* Dynamic security layer is provided by `AuthorizingFilter`, also a pattern based access control where roles, users and autorisations can be changed at runtime and backed in database.

# Authorization
An access to URLs and having the following properties:
* method:  `GET`, `POST`, `PUT`, `DELETE` or _`null`_ for all of them. Defined the HTTP method enabling this authorization.
* pattern: Regular expression of the URL to match:
  * `.*`: any URL
  * `^rest/.*`: any REST URL
  * `^rest/my-resource/\d+`: access to `my-resource` by their identifier only.
* type: 
  * `ui`: The URL correponds to a navigation path. This authorization will be check in the browser. Since this kind of authorization could be overridden by the user at the browser side, it is not really  a high security concern but is used to disable, hide or delete the UI component the user should not see. As base practices, this ling of authorization **must** be associated to a corresponding `api` authorization. 
  * `api`: The URL corresponds to a REST path
# Role
Simple logical name aggregating authorizations.
# User
A principal user
# System Admin
A principal user having an `api` authorization with the `.*` pattern.
# Role Assignment
A role associated to a user. A user can have any amount of role. The role `USER` (even if it is not defined) is granted to any authenticated user.