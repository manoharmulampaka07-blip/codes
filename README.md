# AWS IAM User Group Permissions

This example demonstrates least-privilege AWS IAM user membership.

| User | Group | Permissions |
|---|---|---|
| `user-1` | `S3-Support` | S3 read-only |
| `user-2` | `EC2-Support` | EC2 read-only |
| `user-3` | `EC2-Admin` | View, start, and stop EC2 instances |

## Deploy

```bash
aws cloudformation deploy \
  --template-file iam-permissions.yaml \
  --stack-name user-group-permissions \
  --capabilities CAPABILITY_NAMED_IAM
```

The CloudFormation template creates three IAM users, three IAM groups, and the required policies. It intentionally does not create console passwords or access keys.
