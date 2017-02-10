Authorization in appy is implemented via the hapi ``scope`` endpoint property and the appy permission system.  Before we discuss the permission system, lets have a quick explanation of how scopes work.

# Scopes

A scope object is just an array of string values.  In a nutshell, if an endpoint's scope property contains values, whenever a user authenticates their auth credentials must contain a scope object that has at least one value that matches a value in the endpoint's scope in order for them to be authorized to access that endpoint.  To further clarify, consider this example:

Endpoint ``X`` contains a scope array with values ['root','readUser'].  User ``A`` authenticates with a scope credential with values ['root','updateUser','createUser'], user ``B`` with values ['readUser','updateUser','createUser'] and user ``C`` with values ['updateUser','createUser','deleteUser'].

In this example, both user ``A`` and user ``B`` will be authorized to access endpoint ``X`` since their scope contains at least one value in the endpoint's scope.  However user ``C`` will be denied access to endpoint ``X`` due to insufficient scope.

# appy Permission System

User scopes in appy are generated based on a combination of the user's ``Role``, ``Groups``, and ``Permissions``.  Each user is required to be assigned to a role, and can optionally be associated with one or groups.  Users, roles, and groups can in turn each be associated with one or more permissions.  When a permission is assigned to a user, role, or group, an ``enabled`` property comes along with the association, which can either be set to true or false.  

A user's `effective` permissions result from a combination of their assigned permissions and any permissions assigned to their role or groups.  The ``enabled`` flag allows permissions to override each other based on priority, with user permissions containing the highest priority, followed by group permissions then role permissions.  