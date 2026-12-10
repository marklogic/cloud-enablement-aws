# MarkLogic CloudFormation Template on AWS

The CloudFormation templates provide options to launch MarkLogic clusters with different settings. The parameterized templates will ask users to choose configurations prior to launch. With the chosen setting, the template will create resources by AWS service including but not limited to Elastic Compute Cloud, Elastic Block Storage, Virtual Private Cloud, DynamoDB, Simple Notification Service, CloudWatch, Lambda Functions, Elastic Load Balancer.

This repository contains master templates, sub-templates and other resources that are used by CloudFormation such as Lambda function source code. This is a quick start deployment architecture. Users are encouraged to customize the templates to fit their needs for different purpose.

For deploying MarkLogic on Azure, please visit [cloud-enablement-azure](https://github.com/marklogic/cloud-enablement-azure).

## Getting Started

| Template Type | Launch in US West 2 (Oregon) |
| -- | -- |
| MarkLogic in New VPC | [![Launch Stack](https://cdn.rawgit.com/buildkite/cloudformation-launch-stack-button-svg/master/launch-stack.svg)](https://console.aws.amazon.com/cloudformation/home#/stacks/new?region=us-west-2&stackName=mlClusterStack&templateURL=https://marklogic-db-template-releases.s3-us-west-2.amazonaws.com/12.0-latest/mlcluster-vpc.template) |
| MarkLogic in Existing VPC | [![Launch Stack](https://cdn.rawgit.com/buildkite/cloudformation-launch-stack-button-svg/master/launch-stack.svg)](https://console.aws.amazon.com/cloudformation/home#/stacks/new?region=us-west-2&stackName=mlClusterStack&templateURL=https://marklogic-db-template-releases.s3-us-west-2.amazonaws.com/12.0-latest/mlcluster.template) |

- To deploy from MarkLogic Website, go to [MarkLogic and Amazon Web Service](https://developer.marklogic.com/products/cloud/aws).
- To deploy from this GitHub repository, click on `Launch Stack` button above.
- To customize the templates, clone this repository and make modification. You can deploy the modifed templates from AWS Web Console or AWS CLI. Refer to [AWS Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html) for instructions.

## Reference Architecture

The CloudFormation templates provide options to launch clusters with different settings. The table below summarizes a few possible settings.

| Option | Allowed Values |
| -- | -- |
| VPC | New or Existing |
| License | PAYG, BYOL |
| Availablity Zone | 1 or 3 |
| Nodes per Zone | 1 to many |

The parameterized templates will ask users to choose configurations prior to launch. With the chosen setting, the template will create resources by AWS service including but not limited to Elastic Compute Cloud, Elastic Block Storage, Virtual Private Cloud, DynamoDB, Simple Notification Service, CloudWatch, Lambda Functions, Elastic Load Balancer. The following image shows a typical architecture of the cluster on AWS.

![](doc/typical_architecture_of_aws_cluster.png)

This directory contains master templates, sub-templates and other resources that are used by templates such as Lambda function source code.

## Documentation

- [MarkLogic Server on AWS Guide](http://docs.marklogic.com/guide/ec2)
- [MarkLogic on AWS](https://developer.marklogic.com/products/cloud/aws)  

## Dynamic Hosts

Starting with MarkLogic 12.1.1, the MarkLogic CloudFormation Templates support [dynamic hosts](https://docs.progress.com/bundle/marklogic-server-administrate-12/page/topics/dynamic-hosts.html). Dynamic hosts are e-nodes that you can add when the transaction volume is heavy and remove when it drops. They do not store data.

Dynamic hosts are created by a separate stack, [`templates/ml-dynamichosts.template`](templates/ml-dynamichosts.template), on top of a MarkLogic cluster stack:

1. Deploy the cluster stack with the 12.1.1 `mlcluster-vpc.template` or `mlcluster.template` and set `EnableDynamicHosts` to `true`. Earlier templates do not have this parameter.
2. Deploy the dynamic hosts stack in the same account and region, with `ParentStackName` should be set to the name of the cluster stack.

### Cluster stack parameter

| Parameter | Default | Description |
| -- | -- | -- |
| `EnableDynamicHosts` | `false` | Set to `true` only if you will deploy the dynamic hosts stack against this cluster. On multi-zone clusters, it also opens ports 9000-9008 on the load balancer for the dynamic hosts. |

### Dynamic hosts stack parameters

| Parameter | Default | Description |
| -- | -- | -- |
| `ParentStackName` | required | Name of the cluster stack.  `EnableDynamicHosts` must be set to `true`. |
| `AdminUser`, `AdminPass` | required | MarkLogic administrator credentials of the cluster. |
| `DynamicHostGroupName` | required | Name of the MarkLogic group to create for the dynamic hosts. It must start with a letter, contain only letters, numbers and hyphens, and cannot be `Default` (with any capitalization). |
| `IsMultiZone` | required | `true` if the cluster was deployed with 3 zones, otherwise `false`. Use the value of the parentcluster stack's `IsMultiZone` output. |
| `DynamicNodesCount` | `0` | Number of dynamic nodes to run (0 or more). Update the dynamic hosts stack with a new value to scale out or in. |
| `DynamicNodeInstanceType` | required | EC2 instance type of the dynamic nodes. It must match the architecture of the AMI used by the cluster stack: an x86_64 type for `AmazonLinux2023`, or a Graviton (arm64) type for `AmazonLinux2023-Graviton` (the cluster stack's `OSType`). |
| `DynamicNodeVolumeSize` | `40` | Root volume size in GB. The minimum is `40`: the root volume holds the 32 GB swap plus at least 8 GB for the OS. |
| `DynamicNodeDataVolumeSize` | `10` | Data volume (`/var/opt/MarkLogic`) size in GB. |

## Additional Notes
### AWS Graviton support in the MarkLogic CloudFormation Templates:

Starting with MarkLogic 12.1.0, the MarkLogic CloudFormation Template supports Amazon Linux 2023 for AWS Graviton. Select the "AmazonLinux2023-Graviton" value from "OSType" parameter and use "InstanceTypeGraviton" parameter to select the graviton instance types to create MarkLogic cluster using the AL2023 AWS Graviton AMI. The default value for the "OSType" parameter is "AmazonLinux2023".

### AmazonLinux2023 support in the MarkLogic CloudFormation Templates:

Starting with MarkLogic 11.3.1 (combined), the MarkLogic CloudFormation Template supports both Amazon Linux 2023 and Amazon Linux 2. Select the "AmazonLinux2023" value from "OSType" parameter to create MarkLogic cluster using the AL2023 AMI. The default value for the "OSType" parameter is "AmazonLinux2023".

MarkLogic on AL2023 does not support GPU devices. Any use of the embedded ONNX libraries will be executed using the host’s CPU. Support for GPUs on AL2023 is being investigated for a future release of MarkLogic Server.

### AWS Classic Load Balancer Removed from Single Zone Deployments:

Since AWS is retiring the Classic Load Balancer (CLB) as of August 15, 2022, the CLB has been removed for single-zone deployments in the MarkLogic CloudFormation templates. The URL in the outputs of the CloudFormation stack is now replaced with a private DNS name, which can be used to access the MarkLogic cluster.

### Python Upgrade for Lambda Functions in the MarkLogic CloudFormation Templates:

The lambda functions in MarkLogic CloudFormation templates used on AWS are now configured to use Python 3.13. AWS has scheduled the end of support for Python 3.9 by December 2025.

### Launch Templates and IMDSv2 support in the MarkLogic CloudFormation Templates:

Starting with MarkLogic 11.1.0, the MarkLogic CloudFormation Templates replaces the use of Launch Configurations with Launch Templates. This ensures that MarkLogic CFT users can make use of all of the Amazon EC2 Auto Scaling features now available in Launch Templates.

Additionally, MarkLogic 11.1.0 adds support for IMDSv2. The IMDSv2 option is set to "required" by default in the 11.1.0 and later CFTs. In order to use MarkLogic Server AMIs before 11.1.0 with the new templates, the templates need to be modified to set IMDSv2 to "optional" as IMDSv2 is not supported in earlier versions of the MarkLogic AMI.

### Build MLCMD RPM for Custom AMIs

Starting with MarkLogic 12.0.0, MLCMD is part of MarkLogic CloudFormation Templates repository. MLCMD is only supported when packaged and used in the MarkLogic AMIs published by Progress on the AWS Marketplace.  If using MLCMD in a custom AMI, Progress Software provides no warranties or support for the custom AMI or the MLCMD packaged and used in the custom AMI. The steps outlined below are provided for information only. We make no representations that the custom AMI will work. In order to build MLCMD rpm for custom AMIs follow the below steps:

Checkout the cloud-enablement-aws repo and run the below make command and RPM will be located under (`build/rpmbuild/RPMS/noarch`):
```
$ make package
```

To clean the build run the below command:
```
$ make clean
```

## Support

The cloud-enablement-aws repository is maintained by MarkLogic Engineering and distributed under the [Apache 2.0 license](https://github.com/marklogic/cloud-enablement-aws/blob/master/LICENSE.TXT). Everyone is encouraged to file bug reports, feature requests, and pull requests through [GitHub](https://github.com/marklogic/cloud-enablement-aws/issues/new). Your input is important and will be carefully considered. However, we can’t promise a specific resolution or timeframe for any request. In addition, MarkLogic provides technical support for [releases](https://github.com/marklogic/cloud-enablement-aws/releases) of cloud-enablement-aws to licensed customers under the terms outlined in the [Support Handbook](http://www.marklogic.com/files/Mark_Logic_Support_Handbook.pdf). For more information or to sign up for support, visit [help.marklogic.com](http://help.marklogic.com).
