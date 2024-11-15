# AWS-CLI

## [Cognito user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/#cli-aws-cognito-idp)
```
aws cognito-idp /?
```

```
aws cognito-idp help
```

### Create

#### [admin-create-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-create-user.html)

```
aws cognito-idp admin-create-user --user-pool-id <user-pool-id> --username <username> --output yaml
```

##### Options: Required

--user-pool-id (string)

> The user pool ID for the user pool where the user will be created.

--username (string)

> The value that you want to set as the  username  sign-in  attribute.

##### Options: Additional
--output (string)

> The formatting style for command output.

--user-attributes (list)

> An array of name-value pairs that contain user attributes and attribute  values  to be set for the user to be created.

### Read
#### [list-users](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/list-users.html)

> Lists users and their basic details in a user pool.

```
aws cognito-idp list-users --user-pool-id <user-pool-id>
```

#### [admin-get-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-get-user.html)

> Gets the specified user by user name in a user pool as an administrator. Works on any user.

```
aws cognito-idp admin-get-user --user-pool-id <user-pool-id> --username <username>
```

#### [get-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/get-user.html)

> Gets the user attributes and metadata for a user. (WITHOUT using IAM policies)

```
aws cognito-idp get-user --access-token <token>
```

--access-token (string)

> A non-expired access token for the user whose information you want to query.

### Update
#### [admin-enable-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-enable-user.html)

> Enables the specified user as an administrator. Works on any user.

```
aws cognito-idp admin-enable-user --user-pool-id <user-pool-id> --username <username>
```

#### [admin-disable-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-disable-user.html)

> Deactivates a user and revokes all access tokens for the user. A deactivated user can't sign in, but still appears in the responses to  GetUser and ListUsers API requests.

```
aws cognito-idp admin-disable-user --user-pool-id <user-pool-id> --username <username>
```

#### [add-custom-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/add-custom-attributes.html)
> Adds additional user attributes to the user pool schema.

```
aws cognito-idp add-custom-attributes --user-pool-id <user-pool-id> --custom-attributes <attributes>
```

--custom-attributes (list)

> An array of custom attributes, such as Mutable and Name.

#### [admin-update-user-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-update-user-attributes.html)

> Updates  the  specified  user's  attributes,  including  developer  attributes, as an administrator. Works on any user. To delete  an  attribute  from  your  user, submit the attribute in your API request with a blank value.

> For custom attributes, you must prepend the custom: prefix to  the  attribute name.

> In  addition  to updating user attributes, this API can also be used to mark phone and email as verified.

```
aws cognito-idp admin-update-user-attributes --user-pool-id <user-pool-id> --username <username> --user-attributes <attributes>
```

--user-attributes (list)

> An array of name-value pairs representing user attributes.

> For  custom  attributes,  you must prepend the custom: prefix to the attribute name.

### Delete
#### [admin-delete-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-delete-user.html)

> Deletes a user as an administrator. Works on any user.

```
aws cognito-idp admin-delete-user --user-pool-id <user-pool-id> --username <username>
```

#### [admin-delete-user-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-delete-user-attributes.html)

> Deletes  the  user attributes in a user pool as an administrator. Works on any user.

```
aws cognito-idp admin-delete-user-attributes --user-pool-id <user-pool-id> --username <username> --user-attribute-names <attributes>
```

--user-attribute-names (list)

>  An  array  of strings representing the user attribute names you want to delete. For custom attributes, you must prepend the custom:  prefix  to  the attribute name.

> Syntax: "string" "string" ...


#### [delete-user](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/delete-user.html)

> Allows a user to delete their own user profile. (WITHOUT using IAM policies)

```
aws cognito-idp delete-user --access-token <token>
```

 --access-token (string)

> A valid access token that Amazon Cognito issued to  the  user  whose user profile you want to delete.

#### [delete-user-attributes](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/delete-user-attributes.html)

> Deletes the attributes for a user. (WITHOUT using IAM policies)

```
aws cognito-idp delete-user-attributes --access-token <token> --user-attribute-names <attributes>
```

 --user-attribute-names (list)
> An array of strings representing the user attribute names  you  want to delete.

 --access-token (string)
> A valid access token that Amazon Cognito issued to  the  user  whose attributes you want to delete.


***


## Blockchain user

### Create

- ### To create user in block-chain two steps are required:
  
  - #### Register user: usually done by CA Admin see details in [fabric-ca guide](https://hyperledger-fabric-ca.readthedocs.io/en/latest/deployguide/use_CA.html#register-an-identity) 
```bash
fabric-ca-client register -d \
    # Using -d flag activates debugging-mode, which is useful if something goes wrong
--id.name <user-name> \
--id.secret <user-password> \
--id.type client \
    # Can have value from the following list [peer, orderer, admin, client]
--id.attrs 'blossom.role=<Blossom AMB Role>' \ 
    # Block-Chain Roles from list: ['Authorizing Official', 'Acquisition Officer', 'License Owner'] 
    # E.g. 'blossom.role=Authorizing Official'
-u <CA URL> \
    # Look up the CA-URL value in AMB configuration
--mspdir <admin-msp-dir>  \
    # E.g. /home/ec2-user/b@-clients/admin-msp (Only Dir-Name, no file)
--tls.certfiles <cert-file.pem>
    # E.g. /home/ec2-user/managedblockchain-tls-chain.pem (Usually .pem file)
```

  - #### Enroll user: creates user certificate file for operating on the AMB
  - #### Alternative to ENROLL can be [ADD](https://hyperledger-fabric-ca.readthedocs.io/en/latest/users-guide.html#adding-an-identity), which is especially useful when the user description exists in JSON format
```bash
fabric-ca-client register -d   \
    # Using -d flag activates debugging-mode, which is useful if something goes wrong
--id.name <user-name> \
--id.secret <user-password> \
--id.type client \
    # Can have value from the following list [peer, orderer, admin, client]
--id.attrs 'blossom.role=Authorizing Official' \
    # Block-Chain Roles from list: ['Authorizing Official', 'Acquisition Officer', 'License Owner'] 
    # E.g. 'blossom.role=Authorizing Official'
-u <CA-URL> \
    # Look up the CA-URL value in AMB configuration
--mspdir <admin-msp-dir>  \
    # E.g. /home/ec2-user/b@-clients/admin-msp (Only Dir-Name, no file)
--tls.certfiles <cert-file.pem>
    # E.g. /home/ec2-user/managedblockchain-tls-chain.pem (Usually .pem file)
```

  - ##### Optional: To view content of the pem-files use the following command. May need to be installed in some EC2 environments
  
```bash
openssl x509 -in <full-path-to-pem-file.pem>  -noout -text
```

### Read
#### List all users
```bash
fabric-ca-client identity list \
--tls.certfiles <cert-file.pem>
    # E.g. /home/ec2-user/managedblockchain-tls-chain.pem (Usually .pem file, TLS certificate not admin certificate)
```

#### List specific user

```bash
fabric-ca-client identity list --tls.certfiles /home/ec2-user/managedblockchain-tls-chain.pem --id <username>
```

### Update



### Delete
- #### Delete of the users at the moment is not possible - AWS did not provide guidance on turning deletion on
- #### The [recommendation from fabric-ca](https://hyperledger-fabric-ca.readthedocs.io/en/latest/users-guide.html#removing-an-identity) describes on the parameters on starting the server, but how to do it in AWS not clear from the AWS documentation
```
fabric-ca-client identity remove <user-name>

```


- [Revoke](https://hyperledger-fabric-ca.readthedocs.io/en/latest/users-guide.html#revoking-a-certificate-or-identity) disables identity and revokes all certificates associated with the identity. The user later can be still re-enrolled (see above)

```bash
fabric-ca-client revoke -d \
--revoke.name <user-name> \
-r <reason> \
# Optionally you can add reason from the following list: \
# [unspecified, keycompromise, cacompromise, affiliationchanged, superseded,\
#  cessationofoperation, certificatehold, removefromcrl, privilegewithdrawn, aacompromise]\
-u https://<user-name>:<user-secret>@<CA-URL> \
--id.type client \
    # Can have value from the following list [peer, orderer, admin, client] \
--mspdir <admin-msp-dir>  \
    # E.g. /home/ec2-user/b@-clients/admin-msp (Only Dir-Name, no file) \
--tls.certfiles <cert-file.pem> \
    # E.g. /home/ec2-user/managedblockchain-tls-chain.pem (Usually .pem file) 
```

***

## [Systems Manager Param Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/param-create-cli.html)

### Create

#### [put-parameter](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ssm/put-parameter.html)

```
aws ssm put-parameter --name <parameter-name> --value <parameter-value> --type <String, StringList, SecureString>
```


### Read

#### [describe-parameters](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ssm/describe-parameters.html)

> Lists all parameters

```
aws ssm describe-parameters
```


#### [get-parameter](https://docs.aws.amazon.com/cli/latest/reference/ssm/get-parameter.html)

> Retrieve a parameter value

```
aws ssm get-parameter --name <parameter-name>
```

--with-decryption
> decrypts the value of the specified SecureString parameter.


#### [get-parameters](https://docs.aws.amazon.com/cli/latest/reference/ssm/get-parameters.html)

```
aws ssm get-parameters --names <parameter-name> <parameter-name> <parameter-name>
```

#### [get-parameter-history](https://docs.aws.amazon.com/cli/latest/reference/ssm/get-parameter-history.html)

> View history of all changes to parameter value

```
aws ssm get-parameter-history --name <parameter-name>
```


### Update

#### [put-parameter --overwrite](https://docs.aws.amazon.com/cli/latest/reference/ssm/put-parameter.html#:~:text=Example%201%3A%20To%20change%20a%20parameter%20value)

```
aws ssm put-parameter --name <parameter-name> --value <parameter-name> --type String --overwrite
```


### Delete

#### [delete-parameter](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ssm/delete-parameter.html)

> Delete a parameter from the system. After deleting a parameter, wait for at least 30 seconds to create a parameter with the same name.

```
aws ssm delete-parameter --name <parameter-name>
```


#### [delete-parameters](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ssm/delete-parameters.html)

> Delete a list of parameters. After deleting a parameter, wait for at least 30 seconds to create a parameter with the same name.

```
aws ssm delete-parameters --names <parameter-name> <parameter-name> "<parameter-name>
```

***


## Secret Storage

### Create



### Read



### Update



### Delete

