# AWS-CLI

## Cognito user
`aws cognito-idp /?`

`aws cognito-idp help`

### Create
`aws cognito-idp admin-create-user --user-pool-id <user-pool-id> --username <username> --output yaml`

#### Options: Required

* --user-pool-id (string)

The user pool ID for the user pool where the user will be created.
* --username (string)

The value that you want to set as the  username  sign-in  attribute.

#### Options: Additional
* --output (string)

The formatting style for command output.
* --user-attributes (list)

An array of name-value pairs that contain user attributes and attribute  values  to be set for the user to be created.



### Read
#### list-users

Lists users and their basic details in a user pool.

`aws cognito-idp list-users --user-pool-id <user-pool-id>`

#### admin-get-user

Gets the specified user by user name in a user pool as an administrator. Works on any user.

`aws cognito-idp admin-get-user --user-pool-id <user-pool-id> --username <username>`

#### get-user

Gets the user attributes and metadata for a user. (WITHOUT using IAM policies)

`aws cognito-idp get-user --access-token <token>`

* --access-token (string)

A non-expired access token for the user whose information you want to query.

### Update
add-custom-attributes

admin-enable-user

admin-disable-user

set-user-settings

update-user-attributes

### Delete
admin-delete-user

admin-delete-user-attributes

delete-user

delete-user-attributes
