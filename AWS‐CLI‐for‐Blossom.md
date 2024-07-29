# AWS-CLI

## [Cognito user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/#cli-aws-cognito-idp)
`aws cognito-idp /?`

`aws cognito-idp help`

### Create

[admin-create-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-create-user.html)

`aws cognito-idp admin-create-user --user-pool-id <user-pool-id> --username <username> --output yaml`

#### Options: Required

--user-pool-id (string)

> The user pool ID for the user pool where the user will be created.

--username (string)

> The value that you want to set as the  username  sign-in  attribute.

#### Options: Additional
--output (string)

> The formatting style for command output.

--user-attributes (list)

> An array of name-value pairs that contain user attributes and attribute  values  to be set for the user to be created.

### Read
#### [list-users](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/list-users.html)

> Lists users and their basic details in a user pool.

`aws cognito-idp list-users --user-pool-id <user-pool-id>`

#### [admin-get-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-get-user.html)

> Gets the specified user by user name in a user pool as an administrator. Works on any user.

`aws cognito-idp admin-get-user --user-pool-id <user-pool-id> --username <username>`

#### [get-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/get-user.html)

> Gets the user attributes and metadata for a user. (WITHOUT using IAM policies)

`aws cognito-idp get-user --access-token <token>`

--access-token (string)

> A non-expired access token for the user whose information you want to query.

### Update
#### [admin-enable-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-enable-user.html)

> Enables the specified user as an administrator. Works on any user.

`aws cognito-idp admin-enable-user --user-pool-id <user-pool-id> --username <username>`

#### [admin-disable-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-disable-user.html)

> Deactivates a user and revokes all access tokens for the user. A deactivated user can't sign in, but still appears in the responses to  GetUser and ListUsers API requests.

`aws cognito-idp admin-disable-user --user-pool-id <user-pool-id> --username <username>`

#### [add-custom-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/add-custom-attributes.html)
> Adds additional user attributes to the user pool schema.

`aws cognito-idp add-custom-attributes --user-pool-id <user-pool-id> --custom-attributes <attributes>`

--custom-attributes (list)

> An array of custom attributes, such as Mutable and Name.

#### [admin-update-user-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-update-user-attributes.html)

> Updates  the  specified  user's  attributes,  including  developer  attributes, as an administrator. Works on any user. To delete  an  attribute  from  your  user, submit the attribute in your API request with a blank value.

> For custom attributes, you must prepend the custom: prefix to  the  attribute name.

> In  addition  to updating user attributes, this API can also be used to mark phone and email as verified.

`aws cognito-idp admin-update-user-attributes --user-pool-id <user-pool-id> --username <username> --user-attributes <attributes>`

--user-attributes (list)

> An array of name-value pairs representing user attributes.

> For  custom  attributes,  you must prepend the custom: prefix to the attribute name.

### Delete
#### [admin-delete-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-delete-user.html)

> Deletes a user as an administrator. Works on any user.

`aws cognito-idp admin-delete-user --user-pool-id <user-pool-id> --username <username>`

#### [admin-delete-user-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-delete-user-attributes.html)

> Deletes  the  user attributes in a user pool as an administrator. Works on any user.

`aws cognito-idp admin-delete-user-attributes --user-pool-id <user-pool-id> --username <username> --user-attribute-names <attributes>`

--user-attribute-names (list)

>  An  array  of strings representing the user attribute names you want to delete.

> For custom attributes, you must prepend the custom:  prefix  to  the attribute name.

> (string)

> Syntax:

> "string" "string" ...


#### [delete-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/delete-user.html)

> Allows a user to delete their own user profile. (WITHOUT using IAM policies)

`aws cognito-idp delete-user --access-token <token>`

 --access-token (string)

> A valid access token that Amazon Cognito issued to  the  user  whose user profile you want to delete.

#### [delete-user-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/delete-user-attributes.html)

> Deletes the attributes for a user. (WITHOUT using IAM policies)

`aws cognito-idp delete-user-attributes --access-token <token> --user-attribute-names <attributes>`

 --user-attribute-names (list)
> An array of strings representing the user attribute names  you  want to delete.

 --access-token (string)
> A valid access token that Amazon Cognito issued to  the  user  whose attributes you want to delete.

***

## Systems Manager Param Store
[page](https://docs.aws.amazon.com/systems-manager/latest/userguide/param-create-cli.html)