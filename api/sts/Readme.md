## Create a user with no permissions

-Create role with no permissions and give out access keys:

aws iam create-user --user-name sts-example
aws iam create-access-key --user-name sts-example --output table

-Copy the acess keys then aws configure

-Test who you are -> aws sts get-caller-identity -> aws sts get-caller-identity --profile sts

-Then -> code ~/.aws/credentials

-Make sure you dont have access to s3 -> aws s3 ls --profile sts


## Create a role

-Create a role that will acess a new resource 
chmod u+xc bin/deploy
./bin/deploy


## Use new user creadentials and assume role

-First add permission:

aws iam put-user-policy \
    --user-name sts-example \
    --policy-name sts-examplepolicy\
    --policy-document file://policy.json

-Secondly assume role:

aws sts assume-role \
--role-arn arn:aws:iam::520555952148:role/my-sts-stack-StsRole-sN5H8OeXn3hV \
--role-session-name s3-sts-example \
--profile sts

-Check user -> aws sts get-caller-identity --profile assumed
--Check permission ->  aws s3 ls --profile assumed

## Cleanup

-First teardown stack in Console

-Delete policy then access keys then user:
aws iam delete-user-policy --user-name sts-example --policy-name sts-examplepolicy
aws iam delete-access-key --access-key-id  AKIAXSM4NPAKPGISNWNK --user-name sts-example
aws iam delete-user --user-name sts-example
