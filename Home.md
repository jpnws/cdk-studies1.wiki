# CDK Studies

## References

[Getting Started with AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/getting_started.html)

[AWS CDK with TypeScript](https://docs.aws.amazon.com/cdk/v2/guide/work-with-cdk-typescript.html)

## Create an AWS Account

Create an AWS account and then an admin user.

1. Sign up for an AWS account, which will create the root user.

   - Secure root user with MFA.

2. Create an admin user.

   - [Enable IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/get-set-up-for-idc.html)
   - Create an admin user for everyday tasks. Avoid using root.
     - [Grant admin access to admin](https://docs.aws.amazon.com/singlesignon/latest/userguide/quick-start-default-idc.html)

## Install AWS CDK CLI

Install the AWS CDK CLI globally using the following NPM command:

```bash
npm install -g aws-cdk
```

or, if you get a permission error:

```bash
sudo npm install -g aws-cdk
```

Run the following command to verify the installation:

```bash
cdk --version
```

## Uninstall AWS CDK CLI

To uninstall the CDK CLI, execute the following command:

```bash
npm uninstall -g aws-cdk
```

## Remove `node_modules` Folder

If you continue to have problems during installation, sometimes it can be due to outdated or out-of-sync node modules.

You can delete the `node_modules` folder from the current directory or delete the global `node_modules` folder.

To locate the global `node_modules` directory, run the command:

```bash
npm config get prefix
```
