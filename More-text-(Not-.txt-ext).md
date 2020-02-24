# ansible 
1. Ansible is Python 2.x ..wont run on python 3.x version. hi
Ansible installation in Censtos. Not supported in windows(Control Server)
Pre-req:
pip install MarkupSafe
pip install xmltodict
pip install pywinrm
pip install ansible

Ansible default port number

Ansible uses SSH for linux
Ansible Uses WinRM for windows.
check if WinRM is installed well..
Ansible inventory
Ansible Commands
Ansible modules
Windows Modules : https://docs.ansible.com/ansible/latest/modules/list_of_windows_modules.html
Ansible Playbooks
Ansile roles.
Ansible Variables.
Using Vault in playbooks for storing Sensitive information.
Ansible with Jinja.
Ansible PUSH...Ansible Pull...With examples...

Ansible Tower

# Lambda calls 

https://medium.com/@dwdraju/python-function-on-aws-lambda-with-api-gateway-endpoint-288eae7617cb

# Bible 
https://medium.com/@dwdraju/python-function-on-aws-lambda-with-api-gateway-endpoint-288eae7617cb
file:///home/rahu/0del/_working/sunilawsbit/awsbit/bible

# Cloudformation autoscaling sample 
https://medium.com/@dwdraju/python-function-on-aws-lambda-with-api-gateway-endpoint-288eae7617cb
file:///home/rahu/0del/_working/sunilawsbit/awsbit/bible
file:///home/rahu/0del/_working/sunilawsbit/awsbit/Cloudformation_Autoscaling_Sample

# CloudFormation _role_template 
{
  "AWSTemplateFormatVersion" : "2010-09-09",
  "Description" : "AWS CloudFormation for KEL for Creating IAM ROle",
  "Parameters" : {
    "AccountName" : {
      "Type" : "String",
      "Description" : "Select the short name for the account you are deploying this to"
   },
   "IAccountName" : {
      "Type" : "String",
      "Description" : "The short name for the ION account you are deploying this to"
   },
   "IAccountNumber" : {
      "Type" : "String",
      "Description" : "The ION account number that ION has its IAM users located in"
   },
   "IAqsS3BucketName" : {
      "Type" : "String",
      "Description" : "The ION AQS S3 bucket name",
      "AllowedValues" : ["test_role-icctst-ionce-aqs-auto-us-east-1", "test_role-icctst-ionce-aqs-stage-us-east-1", "test_role-iccprd-ionce-aqs-us-east-1"]
   },
    "prefix":{
     "Type":"String",
     "Description":"Prefix for the deployment and it is Mandatory field"
     }
  },
  "Resources" : {
    "KELRole": {
       "Type": "AWS::IAM::Role", 
       "Properties": {
          "AssumeRolePolicyDocument": {
             "Version" : "2012-10-17",
             "Statement": [ {
                "Effect": "Allow",
                "Principal": {
                   "Service": [ "ec2.amazonaws.com" ]
                },
                "Action": [ "sts:AssumeRole" ]
             } ]
          },
          "Path": "/"
       }
     },
    "KELPolicies" : {
        "Type" : "AWS::IAM::Policy",  
        "Properties" : {
          "PolicyName" : "KELPolicies",
          "Roles" : [ { "Ref" : "KELRole" } ], 
          "PolicyDocument": {
            "Version" : "2012-10-17",
            "Statement": [
              {
                  "Effect": "Allow",
                  "Action": [ "s3:List*" , "s3:Get*" ],
                  "Resource": [
                      { "Fn::Join" : ["", ["arn:aws:s3:::aws-codedeploy-", { "Ref" : "AWS::Region" }, "*" ]] }
                  ]
              },
              {
                  "Effect": "Allow",
                  "Action": [
                      "s3:GetObject",
                      "s3:ListBucket",
                      "s3:PutObject",
                      "s3:DeleteObject",
                      "s3:ListObject"
                  ],
                  "Resource": [
                      { "Fn::Join" : ["", ["arn:aws:s3:::test_role-", { "Ref" : "AccountName" } , "-appdata-", { "Ref" : "AWS::Region" }  , "/mingle/*"  ]]}
                  ]
              },
              {
                  "Effect": "Allow",
                  "Action": [ "s3:ListBucket" ],
                  "Resource": [
                      { "Fn::Join" : ["", ["arn:aws:s3:::test_role-", { "Ref" : "AccountName" } , "-appdata-", { "Ref" : "AWS::Region" }  , "*"  ]]}
                  ]
              },
              {
                  "Effect": "Allow",
                  "Action": [
                      "dynamodb:GetItem",
                      "dynamodb:Scan",
                      "dynamodb:PutItem",
                      "dynamodb:UpdateItem",
                      "dynamodb:DescribeTable"
                  ],
                  "Resource": [
                      {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/ServiceRegistry"]]}
                  ]
              },
              {
                        "Effect": "Allow",
                        "Action": 
                                [                                    
                                    "ec2:DescribeAddresses", 
                                    "ec2:DescribeAvailabilityZones", 
                                    "ec2:DescribeImages", 
                                    "ec2:DescribeInstanceAttribute", 
                                    "ec2:DescribeInstanceStatus", 
                                    "ec2:DescribeInstances", 
                                    "ec2:DescribeRegions",   
                                    "ec2:DescribeTags", 
                                    "ec2:DescribeVolumeAttribute", 
                                    "ec2:DescribeVolumeStatus", 
                                    "ec2:DescribeVolumes"
                                ], 
                        "Resource": "*"
                    },
                    {
                         "Effect": "Allow",
                         "Action": "cloudsearch:*",
                         "Resource": [
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "searchidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "gdbgrpsrhidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "gdbrelsrhidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "gdburrsrhidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "mgsrhidx" ]]}             
                         ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "dynamodb:*",
                         "Resource": [
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBBODContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBGroupContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBRelationshipContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBUserContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBBODContent/index/guid-index"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBGroupContent/index/guid-index"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBUserContent/index/guid-index"]]}
                         ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "sqs:*",
                         "Resource": [
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-GraphDBNotificationQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-GraphDBQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-IONInboxQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-MingleSearchTransferQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-EmailNotificationQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-IONOutboxQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-TenantdbupgradeQueue"]]}
                         ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "swf:*",
                         "Resource": [
                          {"Fn::Join": ["", ["arn:aws:swf:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":/domain/", { "Ref" : "prefix" } , "jobs*" ]]}
                          ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "elasticache:*",
                         "Resource": "*"
                    },
                    {
                         "Effect": "Allow",
                         "Action": "cloudfront:*",
                         "Resource": "*"
                    },
                    
                    {   
                        "Effect": "Allow",
                        "Action": [
                          
                            "elasticloadbalancing:DescribeInstanceHealth",
                            "elasticloadbalancing:DescribeLoadBalancerAttributes",
                            "elasticloadbalancing:DescribeLoadBalancers"
                            
                        ],
                        "Resource": "*"

                    },
                    {

                        
                        "Effect": "Allow",
                        "Action": [
                            "elasticloadbalancing:DeregisterInstancesFromLoadBalancer",
                            "elasticloadbalancing:RegisterInstancesWithLoadBalancer"
                        ],
                        "Resource": [

                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELIFSAS*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELWEBSERVPINGSERV*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELMINGLEPROV*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELMINGLEWEBSERVICE*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELCOLLABO*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELPORTAL*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELIFS*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELIFSSCIM*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELBRIDGE*" ] ] }
                        ]
                    },
                    {
                      "Effect": "Allow",
                      "Action": [
                        "codedeploy:CreateDeployment",
                        "codedeploy:GetDeployment",
                        "codedeploy:ListDeployments",
                        "codedeploy:ListDeploymentInstances",
                        "codedeploy:GetDeploymentInstance"
                        ],
                        "Resource": { "Fn::Join": [ "", [ "arn:aws:codedeploy:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":deploymentgroup:Mingle*" ] ] }
                    },
                    {
                      "Effect": "Allow",
                      "Action": [
                        "codedeploy:GetDeploymentConfig"
                      ],
                      "Resource": { "Fn::Join": [ "", [ "arn:aws:codedeploy:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":deploymentconfig:*" ] ] }
                    },
                    {
                      "Effect": "Allow",
                      "Action": [
                        "codedeploy:GetApplicationRevision",
                        "codedeploy:RegisterApplicationRevision",
                        "codedeploy:GetApplication"
                      ],
                      "Resource": { "Fn::Join": [ "", [ "arn:aws:codedeploy:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":application:Mingle*" ] ] }
                    }                     
            ]
          }
        }  
    },

    "KELIONCEAccessPolicy" : {
      "Type" : "AWS::IAM::Policy",  
        "Properties" : {
          "PolicyName" : "KELIONCEAccessPolicy",
          "Roles" : [ { "Ref" : "KELRole" } ], 
          "PolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
              {
                "Sid": "IONs3Access",
                "Effect": "Allow",
                "Action": [
                  "s3:*"
                ],
                "Resource": [
                  { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "IAqsS3BucketName" }, "*"  ]]}
                ]
              },
              {
                "Sid": "IONsqsAccess",
                "Effect": "Allow",
                "Action": [
                  "sqs:DeleteMessage",
                  "sqs:GetQueueAttributes",
                  "sqs:ReceiveMessage"
                ],
                "Resource": [
                  { "Fn::Join" : ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" }, ":", { "Ref" : "IAccountNumber" }, ":", { "Ref" : "AccountName" }, "*"  ]]}
                ]
              }
            ]     
          }    
        }
    },

    "KELInstanceProfile" : {
      "Type" : "AWS::IAM::InstanceProfile",
      "Properties" : {
        "Path" : "/",
        "Roles" : [ { "Ref" : "KELRole"} ]
      }
    }
    },
  "Outputs" : {
    "KELInstanceProfile" : {
      "Value" :  { "Ref" : "KELInstanceProfile" }
    },
     "KELROLE" : {
      "Value" :  { "Ref" : "KELRole" }
    }
  }
}



# CLoudformation Test Template 
{
  "AWSTemplateFormatVersion" : "2010-09-09",
  "Description" : "AWS CloudFormation for KEL for Creating IAM ROle",
  "Parameters" : {
    "AccountName" : {
      "Type" : "String",
      "Description" : "Select the short name for the account you are deploying this to"
   },
   "IAccountName" : {
      "Type" : "String",
      "Description" : "The short name for the ION account you are deploying this to"
   },
   "IAccountNumber" : {
      "Type" : "String",
      "Description" : "The ION account number that ION has its IAM users located in"
   },
   "IAqsS3BucketName" : {
      "Type" : "String",
      "Description" : "The ION AQS S3 bucket name",
      "AllowedValues" : ["test_role-icctst-ionce-aqs-auto-us-east-1", "test_role-icctst-ionce-aqs-stage-us-east-1", "test_role-iccprd-ionce-aqs-us-east-1"]
   },
    "prefix":{
     "Type":"String",
     "Description":"Prefix for the deployment and it is Mandatory field"
     }
  },
  "Resources" : {
    "KELRole": {
       "Type": "AWS::IAM::Role", 
       "Properties": {
          "AssumeRolePolicyDocument": {
             "Version" : "2012-10-17",
             "Statement": [ {
                "Effect": "Allow",
                "Principal": {
                   "Service": [ "ec2.amazonaws.com" ]
                },
                "Action": [ "sts:AssumeRole" ]
             } ]
          },
          "Path": "/"
       }
     },
    "KELPolicies" : {
        "Type" : "AWS::IAM::Policy",  
        "Properties" : {
          "PolicyName" : "KELPolicies",
          "Roles" : [ { "Ref" : "KELRole" } ], 
          "PolicyDocument": {
            "Version" : "2012-10-17",
            "Statement": [
              {
                  "Effect": "Allow",
                  "Action": [ "s3:List*" , "s3:Get*" ],
                  "Resource": [
                      { "Fn::Join" : ["", ["arn:aws:s3:::aws-codedeploy-", { "Ref" : "AWS::Region" }, "*" ]] }
                  ]
              },
              {
                  "Effect": "Allow",
                  "Action": [
                      "s3:GetObject",
                      "s3:ListBucket",
                      "s3:PutObject",
                      "s3:DeleteObject",
                      "s3:ListObject"
                  ],
                  "Resource": [
                      { "Fn::Join" : ["", ["arn:aws:s3:::test_role-", { "Ref" : "AccountName" } , "-appdata-", { "Ref" : "AWS::Region" }  , "/mingle/*"  ]]}
                  ]
              },
              {
                  "Effect": "Allow",
                  "Action": [ "s3:ListBucket" ],
                  "Resource": [
                      { "Fn::Join" : ["", ["arn:aws:s3:::test_role-", { "Ref" : "AccountName" } , "-appdata-", { "Ref" : "AWS::Region" }  , "*"  ]]}
                  ]
              },
              {
                  "Effect": "Allow",
                  "Action": [
                      "dynamodb:GetItem",
                      "dynamodb:Scan",
                      "dynamodb:PutItem",
                      "dynamodb:UpdateItem",
                      "dynamodb:DescribeTable"
                  ],
                  "Resource": [
                      {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/ServiceRegistry"]]}
                  ]
              },
              {
                        "Effect": "Allow",
                        "Action": 
                                [                                    
                                    "ec2:DescribeAddresses", 
                                    "ec2:DescribeAvailabilityZones", 
                                    "ec2:DescribeImages", 
                                    "ec2:DescribeInstanceAttribute", 
                                    "ec2:DescribeInstanceStatus", 
                                    "ec2:DescribeInstances", 
                                    "ec2:DescribeRegions",   
                                    "ec2:DescribeTags", 
                                    "ec2:DescribeVolumeAttribute", 
                                    "ec2:DescribeVolumeStatus", 
                                    "ec2:DescribeVolumes"
                                ], 
                        "Resource": "*"
                    },
                    {
                         "Effect": "Allow",
                         "Action": "cloudsearch:*",
                         "Resource": [
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "searchidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "gdbgrpsrhidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "gdbrelsrhidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "gdburrsrhidx" ]]},
                         {"Fn::Join": ["", ["arn:aws:cloudsearch:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":domain/", { "Ref" : "prefix" } , "mgsrhidx" ]]}             
                         ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "dynamodb:*",
                         "Resource": [
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBBODContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBGroupContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBRelationshipContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBUserContent"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBBODContent/index/guid-index"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBGroupContent/index/guid-index"]]},
                         {"Fn::Join": ["", ["arn:aws:dynamodb:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":table/", { "Ref" : "prefix" } , "-GraphDBUserContent/index/guid-index"]]}
                         ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "sqs:*",
                         "Resource": [
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-GraphDBNotificationQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-GraphDBQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-IONInboxQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-MingleSearchTransferQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-EmailNotificationQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-IONOutboxQueue"]]},
                         {"Fn::Join": ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":", { "Ref" : "prefix" } , "-TenantdbupgradeQueue"]]}
                         ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "swf:*",
                         "Resource": [
                          {"Fn::Join": ["", ["arn:aws:swf:", { "Ref" : "AWS::Region" } ,":", { "Ref" : "AWS::AccountId" }, ":/domain/", { "Ref" : "prefix" } , "jobs*" ]]}
                          ]
                    },
                    {
                         "Effect": "Allow",
                         "Action": "elasticache:*",
                         "Resource": "*"
                    },
                    {
                         "Effect": "Allow",
                         "Action": "cloudfront:*",
                         "Resource": "*"
                    },
                    
                    {   
                        "Effect": "Allow",
                        "Action": [
                          
                            "elasticloadbalancing:DescribeInstanceHealth",
                            "elasticloadbalancing:DescribeLoadBalancerAttributes",
                            "elasticloadbalancing:DescribeLoadBalancers"
                            
                        ],
                        "Resource": "*"

                    },
                    {

                        
                        "Effect": "Allow",
                        "Action": [
                            "elasticloadbalancing:DeregisterInstancesFromLoadBalancer",
                            "elasticloadbalancing:RegisterInstancesWithLoadBalancer"
                        ],
                        "Resource": [

                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELIFSAS*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELWEBSERVPINGSERV*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELMINGLEPROV*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELMINGLEWEBSERVICE*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELCOLLABO*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELPORTAL*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELIFS*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELIFSSCIM*" ] ] },
                            { "Fn::Join": [ "", [ "arn:aws:elasticloadbalancing:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":loadbalancer/ELBKELBRIDGE*" ] ] }
                        ]
                    },
                    {
                      "Effect": "Allow",
                      "Action": [
                        "codedeploy:CreateDeployment",
                        "codedeploy:GetDeployment",
                        "codedeploy:ListDeployments",
                        "codedeploy:ListDeploymentInstances",
                        "codedeploy:GetDeploymentInstance"
                        ],
                        "Resource": { "Fn::Join": [ "", [ "arn:aws:codedeploy:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":deploymentgroup:Mingle*" ] ] }
                    },
                    {
                      "Effect": "Allow",
                      "Action": [
                        "codedeploy:GetDeploymentConfig"
                      ],
                      "Resource": { "Fn::Join": [ "", [ "arn:aws:codedeploy:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":deploymentconfig:*" ] ] }
                    },
                    {
                      "Effect": "Allow",
                      "Action": [
                        "codedeploy:GetApplicationRevision",
                        "codedeploy:RegisterApplicationRevision",
                        "codedeploy:GetApplication"
                      ],
                      "Resource": { "Fn::Join": [ "", [ "arn:aws:codedeploy:", { "Ref": "AWS::Region" }, ":", { "Ref": "AWS::AccountId" }, ":application:Mingle*" ] ] }
                    }                     
            ]
          }
        }  
    },

    "KELIONCEAccessPolicy" : {
      "Type" : "AWS::IAM::Policy",  
        "Properties" : {
          "PolicyName" : "KELIONCEAccessPolicy",
          "Roles" : [ { "Ref" : "KELRole" } ], 
          "PolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
              {
                "Sid": "IONs3Access",
                "Effect": "Allow",
                "Action": [
                  "s3:*"
                ],
                "Resource": [
                  { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "IAqsS3BucketName" }, "*"  ]]}
                ]
              },
              {
                "Sid": "IONsqsAccess",
                "Effect": "Allow",
                "Action": [
                  "sqs:DeleteMessage",
                  "sqs:GetQueueAttributes",
                  "sqs:ReceiveMessage"
                ],
                "Resource": [
                  { "Fn::Join" : ["", ["arn:aws:sqs:", { "Ref" : "AWS::Region" }, ":", { "Ref" : "IAccountNumber" }, ":", { "Ref" : "AccountName" }, "*"  ]]}
                ]
              }
            ]     
          }    
        }
    },

    "KELInstanceProfile" : {
      "Type" : "AWS::IAM::InstanceProfile",
      "Properties" : {
        "Path" : "/",
        "Roles" : [ { "Ref" : "KELRole"} ]
      }
    }
    },
  "Outputs" : {
    "KELInstanceProfile" : {
      "Value" :  { "Ref" : "KELInstanceProfile" }
    },
     "KELROLE" : {
      "Value" :  { "Ref" : "KELRole" }
    }
  }
}

# {
"AWSTemplateFormatVersion":"2010-09-09",
"Description":"AWS CloudFormation for Mingle my Cloud Content with Auto Scaling configuration",
"Parameters":{
	"CERootInstanceProfile":{
		"Description":"Name of the CE RootInstanceProfile",
		"Type":"String",
		"MinLength":"1",
		"MaxLength":"255",
		"AllowedPattern":"[\\x20-\\x7E]*",
		"ConstraintDescription":"Can contain only ASCII characters."
	},
	"AccountName":{
		"Type":"String",
		"Description":"Select the short name for the account you are deploying this to"
	},
	"KeyName":{
		"Description":"Name of an existing EC2 KeyPair to enable SSH access to the instances",
		"Type":"String",
		"MinLength":"1",
		"MaxLength":"64",
		"AllowedPattern":"[-_ a-zA-Z0-9]*",
		"ConstraintDescription":"Can contain only alphanumeric characters, spaces, dashes and underscores."
	},
	"prefix":{
		"Type":"String",
		"Description":"Customer Prefix and it is Mandatory field"
	},
	"elbrunno":{
		"Type":"String",
		"Description":"ELB Runmber. Use this when you want to deploy more than 1 deployment on same account"
	},
	"AZ":{
		"Description":"Comma delimited list of AvailabilityZones where the instances will be created",
		"Type":"CommaDelimitedList"
	},
	"ASGSubnets":{
		"Description":"Comma delimited list of Auto Scaling Group subnets where the instances will be created",
		"Type":"CommaDelimitedList"
	},
	"PublicELBSubnets":{
		"Description":"Comma delimited list of public ELB subnets where the ELBs will be created",
		"Type":"CommaDelimitedList"
	},
	"mingleappsg":{
		"Type":"String",
		"Description":"Mingle application security group"
	},
	"minglewebsg":{
		"Type":"String",
		"Description":"Mingle Web application security group"
	},
	
	"certificatename":{
		"Type":"String",
		"Description":"Certificate name"
	},
	"defaultsg":{
		"Type":"String",
		"Description":"Default security group"
	},
	"outboundinternetsg":{
		"Type":"String",
		"Description":"Outbound Internet security group"
	},
	"privateelbsecuritygroup":{
		"Type":"String",
		"Description":"Private elb securitygroup"
	},
	"publicelbsecuritygroup":{
		"Type":"String",
		"Description":"Public security group"
	},
	"instancerole":{
		"Description":"Role of Instances being launched",
		"Type":"String"
	},
	"HostedZone":{
		"Type":"String",
		"Description":"The DNS name of an existing Amazon Route 53 hosted zone"
	},
	"S3InitialPath":{
		"Type":"String",
		"Description":"s3 initial path"
	},
	"pillarroot":{
		"Type":"String",
		"Description":"Pillar Root used for identifying data elements with pillar"
	},
	"AMIID":{
		"Description":"AMI ID",
		"Type":"String"
	},
	"RenameSystemURL":{
		"Description":"The URL where the rename-system.ps1 script is located.",
		"Type":"String"
	},
	"CECapacity":{
		"Type":"String",
		"Description":"CE Auto Scaling Group Desired Capacity"
	},
	"CEType":{
		"Description":"CE Server EC2 instance type",
		"Type":"String",
		"ConstraintDescription":"must be a valid EC2 instance type."
	},
	"DomainName":{
		"Description":"The domain name of the AD Domain that IR will join.",
		"Type":"String"
	},
	"OU":{
		"Description":"The OU for the app when the domain is joined.",
		"Type":"String"
	},
	"NightlyTag":{
		"Type":"String",
		"Description":"Value to use for Nightly tag on resources."
	},
	"OwnerTag":{
		"Type":"String",
		"Description":"Value to use for Owner tag on resources."
	}
},
"Resources":{
	"CESNSTopic":{
		"Type":"AWS::SNS::Topic"
	},
	"CEBGSERVER":{
		"Type":"AWS::AutoScaling::AutoScalingGroup",
		"Properties":{
			"AvailabilityZones":{
				"Ref":"AZ"
			},
			"VPCZoneIdentifier":{
				"Ref":"ASGSubnets"
			},
			"MinSize":{
				"Ref":"CECapacity"
			},
			"MaxSize":"5",
			"NotificationConfiguration":{
				"TopicARN":{
					"Ref":"CESNSTopic"
				},
				"NotificationTypes":[
					"autoscaling:EC2_INSTANCE_LAUNCH",
					"autoscaling:EC2_INSTANCE_LAUNCH_ERROR",
					"autoscaling:EC2_INSTANCE_TERMINATE",
					"autoscaling:EC2_INSTANCE_TERMINATE_ERROR"
				]
			},
			"DesiredCapacity":{
				"Ref":"CECapacity"
			},
			"LaunchConfigurationName":{
				"Ref":"CELAUNCHCONFIG"
			},
			"Tags":[
				{
					"Key":"Service",
					"Value":"CE-11.1:app",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Product",
					"Value":"mingle",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Name",
					"Value":{
						"Fn::Join":[
							"-",
							[
								"CEBGSERVER",
								{
									"Ref":"prefix"
								}
							]
						]
					},
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Network",
					"Value":"public",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Nightly",
					"Value":{
						"Ref":"NightlyTag"
					},
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Owner",
					"Value":{
						"Ref":"OwnerTag"
					},
					"PropagateAtLaunch":"true"
				}
			]
		}
	},
	"CELAUNCHCONFIG":{
		"Type":"AWS::AutoScaling::LaunchConfiguration",
		"Metadata":{
			"AWS::CloudFormation::Init":{
				"config":{
					"files":{
						"c:\\Windows\\cwi\\wininit.params":{
							"content":{
								"Fn::Join":[
									"",
									[
										"[CE]\n",
										"stack=",
										{
											"Ref":"AWS::StackId"
										},
										"\n",
										"region=",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"CustPrefix=",
										{
											"Ref":"prefix"
										},
										"\n"
									]
								]
							}
						},
						"c:\\Windows\\Temp\\rename-system.ps1":{
							"source":{
								"Ref":"RenameSystemURL"
							}
						},
						"c:\\Windows\\Temp\\grains":{
							"content":{
								"Fn::Join":[
									"",
									[
										"HostedZone: ",
										{
											"Ref":"HostedZone"
										},
										"\n",
										"s3bucketname: ",
										{
											"Fn::Join":[
												"",
												[
													"kel-",
													{
														"Ref":"AccountName"
													},
													"-appdata-",
													{
														"Ref":"AWS::Region"
													}
												]
											]
										},
										"\n",
										"S3InitialPath: ",
										{
											"Ref":"S3InitialPath"
										},
										"\n",
										"S3Region: ",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"region: ",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"prefix: ",
										{
											"Ref":"prefix"
										},
										"\n",
										"AccountName: ",
										{
											"Ref":"AccountName"
										},
										"\n",
										"pillarroot: ",
										{
											"Ref":"pillarroot"
										},
										"\n",
										"role: ",
										{
											"Ref":"instancerole"
										},
										"-bg\n"
									]
								]
							}
						},
						"c:\\Windows\\cwi\\hooks.d\\cfn-auto-reloader.conf":{
							"content":{
								"Fn::Join":[
									"",
									[
										"[cfn-auto-reloader-hook]\n",
										"triggers=post.update\n",
										"path=Resources.CE.Metadata.AWS::CloudFormation::Init\n",
										"action=cfn-init.exe -v -s ",
										{
											"Ref":"AWS::StackId"
										},
										" -r CE",
										" --region ",
										{
											"Ref":"AWS::Region"
										},
										"\n"
									]
								]
							}
						},
						"C:\\kelbc\\log\\initscript.log":{
							"content":"*****************initscript******************************"
						}
					},
					"commands":{
						"1-execute-rename-system":{
							"command":{
								"Fn::Join":[
									"",
									[
										"powershell.exe -ExecutionPolicy Unrestricted C:\\Windows\\Temp\\rename-system.ps1 -appOU IR -name MGMC-IID -iid -domain ",
										{
											"Ref":"DomainName"
										},
										" ",
										"-credentialsURL s3://kel-",
										{
											"Ref":"AccountName"
										},
										"-credentials-",
										{
											"Ref":"AWS::Region"
										},
										"/mingle/domain/domain-join-creds.json -reboot"
									]
								]
							},
							"ignoreErrors":"true",
							"waitAfterCompletion" : "forever"
						},
						"2-enable-start-codedeploy-agent":{
							"command":"powershell.exe -ExecutionPolicy Unrestricted -Command \" & { Set-Service codedeployagent -StartupType Automatic; Start-Service codedeployagent }\" "
						},
						"3-signal-success":{
							"command":{
								"Fn::Join":[
									"",
									[
										"cfn-signal.exe -e 0 \"",
										{
											"Fn::Base64":{
												"Ref":"CEBGWaitHandle"
											}
										},
										"\""
									]
								]
							},
							"waitAfterCompletion":"25"
						}
					}
				}
			}
		},
		"Properties":{
			"ImageId":{
				"Ref":"AMIID"
			},
			"SecurityGroups":[
				{
					"Ref":"defaultsg"
				},
				{
					"Ref":"outboundinternetsg"
				},
				{
					"Ref":"mingleappsg"
				}
			],
			"InstanceType":{
				"Ref":"CEType"
			},
			"EbsOptimized":"true",
			"KeyName":{
				"Ref":"KeyName"
			},
			"IamInstanceProfile":{
				"Ref":"CERootInstanceProfile"
			},
			"BlockDeviceMappings":[
				{
					"DeviceName":"/dev/sda1",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				},
				{
					"DeviceName":"xvdd",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				},
				{
					"DeviceName":"xvde",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				}
			],
			"UserData":{
				"Fn::Base64":{
					"Fn::Join":[
						"",
						[
							"<powershell>\n",
							"cfn-init.exe -v -s ",
							{
								"Ref":"AWS::StackId"
							},
							" -r CELAUNCHCONFIG",
							" --region ",
							{
								"Ref":"AWS::Region"
							},
							"\n",
							"</powershell>"
						]
					]
				}
			}
		}
	},
	"CEBGWaitHandle":{
		"Type":"AWS::CloudFormation::WaitConditionHandle"
	},
	"CEBGWaitCondition":{
		"Type":"AWS::CloudFormation::WaitCondition",
		"Properties":{
			"Handle":{
				"Ref":"CEBGWaitHandle"
			},
			"Timeout":"7200",
			"Count":{
				"Ref":"CECapacity"
			}
		}
	},
	"CEAutoBGscaleUpPolicy":{
		"Type":"AWS::AutoScaling::ScalingPolicy",
		"Properties":{
			"AdjustmentType":"PercentChangeInCapacity",
			"AutoScalingGroupName":{
				"Ref":"CEBGSERVER"
			},
			"Cooldown":"300",
			"ScalingAdjustment":"50"
		}
	},
	"CEBGAutoscaleDownPolicy":{
		"Type":"AWS::AutoScaling::ScalingPolicy",
		"Properties":{
			"AdjustmentType":"PercentChangeInCapacity",
			"AutoScalingGroupName":{
				"Ref":"CEBGSERVER"
			},
			"Cooldown":"300",
			"ScalingAdjustment":"-33"
		}
	},
	"CEBGCloudWatchCPUAlarmHigh":{
		"Type":"AWS::CloudWatch::Alarm",
		"Properties":{
			"AlarmDescription":"SNS Notification if CPU Util is Higher than 90% for 10 mins",
			"MetricName":"CPUUtilization",
			"Namespace":"AWS/EC2",
			"Statistic":"Average",
			"Period":"300",
			"EvaluationPeriods":"2",
			"Threshold":"90",
			"AlarmActions":[
				{
					"Ref":"CEAutoBGscaleUpPolicy"
				},
				{
					"Ref":"CESNSTopic"
				}
			],
			"Dimensions":[
				{
					"Name":"AutoScalingGroupName",
					"Value":{
						"Ref":"CEBGSERVER"
					}
				}
			],
			"ComparisonOperator":"GreaterThanThreshold"
		}
	},
	"CEBGCloudWatchCPUAlarmLow":{
		"Type":"AWS::CloudWatch::Alarm",
		"Properties":{
			"AlarmDescription":"SNS Notification if CPU Util is less than 70% for 10 mins",
			"MetricName":"CPUUtilization",
			"Namespace":"AWS/EC2",
			"Statistic":"Average",
			"Period":"300",
			"EvaluationPeriods":"2",
			"Threshold":"70",
			"AlarmActions":[
				{
					"Ref":"CEBGAutoscaleDownPolicy"
				},
				{
					"Ref":"CESNSTopic"
				}
			],
			"Dimensions":[
				{
					"Name":"AutoScalingGroupName",
					"Value":{
						"Ref":"CEBGSERVER"
					}
				}
			],
			"ComparisonOperator":"LessThanThreshold"
		}
	},
	"CEWEBUISERVER":{
		"Type":"AWS::AutoScaling::AutoScalingGroup",
		"DependsOn":"CEBGWaitCondition",
		"Properties":{
			"AvailabilityZones":{
				"Ref":"AZ"
			},
			"VPCZoneIdentifier":{
				"Ref":"ASGSubnets"
			},
			"MinSize":{
				"Ref":"CECapacity"
			},
			"MaxSize":"5",
			"NotificationConfiguration":{
				"TopicARN":{
					"Ref":"CESNSTopic"
				},
				"NotificationTypes":[
					"autoscaling:EC2_INSTANCE_LAUNCH",
					"autoscaling:EC2_INSTANCE_LAUNCH_ERROR",
					"autoscaling:EC2_INSTANCE_TERMINATE",
					"autoscaling:EC2_INSTANCE_TERMINATE_ERROR"
				]
			},
			"LoadBalancerNames":[
				{
					"Ref":"ELBCEIFS"
				},
				{
					"Ref":"ELBCEPORTAL"
				},
				{
					"Ref":"ELBCECOLLABO"
				}
			],
			"DesiredCapacity":{
				"Ref":"CECapacity"
			},
			"LaunchConfigurationName":{
				"Ref":"CEWEBUILAUNCHCONFIG"
			},
			"Tags":[
				{
					"Key":"Service",
					"Value":"CE-11.1:app",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Product",
					"Value":"mingle",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Name",
					"Value":{
						"Fn::Join":[
							"-",
							[
								"CEWEBUISERVER",
								{
									"Ref":"prefix"
								}
							]
						]
					},
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Network",
					"Value":"public",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Nightly",
					"Value":{
						"Ref":"NightlyTag"
					},
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Owner",
					"Value":{
						"Ref":"OwnerTag"
					},
					"PropagateAtLaunch":"true"
				}
			]
		}
	},
	"CEWEBUILAUNCHCONFIG":{
		"Type":"AWS::AutoScaling::LaunchConfiguration",
		"Metadata":{
			"AWS::CloudFormation::Init":{
				"config":{
					"files":{
						"c:\\Windows\\cwi\\wininit.params":{
							"content":{
								"Fn::Join":[
									"",
									[
										"[CE]\n",
										"stack=",
										{
											"Ref":"AWS::StackId"
										},
										"\n",
										"region=",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"CustPrefix=",
										{
											"Ref":"prefix"
										},
										"\n"
									]
								]
							}
						},
						"c:\\Windows\\Temp\\rename-system.ps1":{
							"source":{
								"Ref":"RenameSystemURL"
							}
						},
						"c:\\Windows\\Temp\\grains":{
							"content":{
								"Fn::Join":[
									"",
									[
										"HostedZone: ",
										{
											"Ref":"HostedZone"
										},
										"\n",
										"s3bucketname: ",
										{
											"Fn::Join":[
												"",
												[
													"kel-",
													{
														"Ref":"AccountName"
													},
													"-appdata-",
													{
														"Ref":"AWS::Region"
													}
												]
											]
										},
										"\n",
										"S3InitialPath: ",
										{
											"Ref":"S3InitialPath"
										},
										"\n",
										"S3Region: ",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"region: ",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"prefix: ",
										{
											"Ref":"prefix"
										},
										"\n",
										"AccountName: ",
										{
											"Ref":"AccountName"
										},
										"\n",
										"pillarroot: ",
										{
											"Ref":"pillarroot"
										},
										"\n",
										"role: ",
										{
											"Ref":"instancerole"
										},
										"-webui\n"
									]
								]
							}
						},
						"c:\\Windows\\cwi\\hooks.d\\cfn-auto-reloader.conf":{
							"content":{
								"Fn::Join":[
									"",
									[
										"[cfn-auto-reloader-hook]\n",
										"triggers=post.update\n",
										"path=Resources.CE.Metadata.AWS::CloudFormation::Init\n",
										"action=cfn-init.exe -v -s ",
										{
											"Ref":"AWS::StackId"
										},
										" -r CE",
										" --region ",
										{
											"Ref":"AWS::Region"
										},
										"\n"
									]
								]
							}
						},
						"C:\\kelbc\\log\\initscript.log":{
							"content":"*****************initscript******************************"
						}
					},
					"commands":{
						"1-execute-rename-system":{
							"command":{
								"Fn::Join":[
									"",
									[
										"powershell.exe -ExecutionPolicy Unrestricted C:\\Windows\\Temp\\rename-system.ps1 -appOU IR -name MGMC-IID -iid -domain ",
										{
											"Ref":"DomainName"
										},
										" ",
										"-credentialsURL s3://kel-",
										{
											"Ref":"AccountName"
										},
										"-credentials-",
										{
											"Ref":"AWS::Region"
										},
										"/mingle/domain/domain-join-creds.json -reboot"
									]
								]
							},
							"ignoreErrors":"true",
							"waitAfterCompletion" : "forever"
						},
						"2-enable-start-codedeploy-agent":{
							"command":"powershell.exe -ExecutionPolicy Unrestricted -Command \" & { Set-Service codedeployagent -StartupType Automatic; Start-Service codedeployagent }\" "
						},
						"3-signal-success":{
							"command":{
								"Fn::Join":[
									"",
									[
										"cfn-signal.exe -e 0 \"",
										{
											"Fn::Base64":{
												"Ref":"CEWEBUIWaitHandle"
											}
										},
										"\""
									]
								]
							},
							"waitAfterCompletion":"25"
						}
					}
				}
			}
		},
		"Properties":{
			"ImageId":{
				"Ref":"AMIID"
			},
			"SecurityGroups":[
				{
					"Ref":"defaultsg"
				},
				{
					"Ref":"outboundinternetsg"
				},
				{
					"Ref":"minglewebsg"
				}
			],
			"InstanceType":{
				"Ref":"CEType"
			},
			"EbsOptimized":"true",
			"KeyName":{
				"Ref":"KeyName"
			},
			"IamInstanceProfile":{
				"Ref":"CERootInstanceProfile"
			},
			"BlockDeviceMappings":[
				{
					"DeviceName":"/dev/sda1",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				},
				{
					"DeviceName":"xvdd",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				},
				{
					"DeviceName":"xvde",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				}
			],
			"UserData":{
				"Fn::Base64":{
					"Fn::Join":[
						"",
						[
							"<powershell>\n",
							"cfn-init.exe -v -s ",
							{
								"Ref":"AWS::StackId"
							},
							" -r CEWEBUILAUNCHCONFIG",
							" --region ",
							{
								"Ref":"AWS::Region"
							},
							"\n",
							"</powershell>"
						]
					]
				}
			}
		}
	},
	"CEWEBUIWaitHandle":{
		"Type":"AWS::CloudFormation::WaitConditionHandle"
	},
	"CEWEBUIWaitCondition":{
		"Type":"AWS::CloudFormation::WaitCondition",
		"DependsOn":"CEWEBUISERVER",
		"Properties":{
			"Handle":{
				"Ref":"CEWEBUIWaitHandle"
			},
			"Timeout":"7200",
			"Count":{
				"Ref":"CECapacity"
			}
		}
	},
	"CEWEBUIAutoscaleUpPolicy":{
		"Type":"AWS::AutoScaling::ScalingPolicy",
		"Properties":{
			"AdjustmentType":"PercentChangeInCapacity",
			"AutoScalingGroupName":{
				"Ref":"CEWEBUISERVER"
			},
			"Cooldown":"300",
			"ScalingAdjustment":"50"
		}
	},
	"CEWEBUIAutoscaleDownPolicy":{
		"Type":"AWS::AutoScaling::ScalingPolicy",
		"Properties":{
			"AdjustmentType":"PercentChangeInCapacity",
			"AutoScalingGroupName":{
				"Ref":"CEWEBUISERVER"
			},
			"Cooldown":"300",
			"ScalingAdjustment":"-33"
		}
	},
	"CEWEBUICloudWatchCPUAlarmHigh":{
		"Type":"AWS::CloudWatch::Alarm",
		"Properties":{
			"AlarmDescription":"SNS Notification if CPU Util is Higher than 90% for 10 mins",
			"MetricName":"CPUUtilization",
			"Namespace":"AWS/EC2",
			"Statistic":"Average",
			"Period":"300",
			"EvaluationPeriods":"2",
			"Threshold":"90",
			"AlarmActions":[
				{
					"Ref":"CEWEBUIAutoscaleUpPolicy"
				},
				{
					"Ref":"CESNSTopic"
				}
			],
			"Dimensions":[
				{
					"Name":"AutoScalingGroupName",
					"Value":{
						"Ref":"CEWEBUISERVER"
					}
				}
			],
			"ComparisonOperator":"GreaterThanThreshold"
		}
	},
	"CEWEBUICloudWatchCPUAlarmLow":{
		"Type":"AWS::CloudWatch::Alarm",
		"Properties":{
			"AlarmDescription":"SNS Notification if CPU Util is less than 70% for 10 mins",
			"MetricName":"CPUUtilization",
			"Namespace":"AWS/EC2",
			"Statistic":"Average",
			"Period":"300",
			"EvaluationPeriods":"2",
			"Threshold":"70",
			"AlarmActions":[
				{
					"Ref":"CEWEBUIAutoscaleDownPolicy"
				},
				{
					"Ref":"CESNSTopic"
				}
			],
			"Dimensions":[
				{
					"Name":"AutoScalingGroupName",
					"Value":{
						"Ref":"CEWEBUISERVER"
					}
				}
			],
			"ComparisonOperator":"LessThanThreshold"
		}
	},
	"CEWEBSERVICESERVER":{
		"Type":"AWS::AutoScaling::AutoScalingGroup",
		"DependsOn":"CEBGWaitCondition",
		"Properties":{
			"AvailabilityZones":{
				"Ref":"AZ"
			},
			"VPCZoneIdentifier":{
				"Ref":"ASGSubnets"
			},
			"MinSize":{
				"Ref":"CECapacity"
			},
			"MaxSize":"5",
			"NotificationConfiguration":{
				"TopicARN":{
					"Ref":"CESNSTopic"
				},
				"NotificationTypes":[
					"autoscaling:EC2_INSTANCE_LAUNCH",
					"autoscaling:EC2_INSTANCE_LAUNCH_ERROR",
					"autoscaling:EC2_INSTANCE_TERMINATE",
					"autoscaling:EC2_INSTANCE_TERMINATE_ERROR"
				]
			},
			"LoadBalancerNames":[
				{
					"Ref":"ELBCEBRIDGE"
				},
				{
					"Ref":"ELBCEMINGLEPROV"
				},
				{
					"Ref":"ELBCEWEBSERVPINGSERV"
				},
				{
					"Ref":"ELBCEIFSAS"
				},
				{
					"Ref":"ELBCEIFSSCIM"
				},
				{
					"Ref":"ELBCEMINGLEWEBSERVICE"
				}
			],
			"DesiredCapacity":{
				"Ref":"CECapacity"
			},
			"LaunchConfigurationName":{
				"Ref":"CEWEBSERVICELAUNCHCONFIG"
			},
			"Tags":[
				{
					"Key":"Service",
					"Value":"CE-11.1:app",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Product",
					"Value":"mingle",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Name",
					"Value":{
						"Fn::Join":[
							"-",
							[
								"CEWEBSERVER",
								{
									"Ref":"prefix"
								}
							]
						]
					},
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Network",
					"Value":"public",
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Nightly",
					"Value":{
						"Ref":"NightlyTag"
					},
					"PropagateAtLaunch":"true"
				},
				{
					"Key":"Owner",
					"Value":{
						"Ref":"OwnerTag"
					},
					"PropagateAtLaunch":"true"
				}
			]
		}
	},
	"CEWEBSERVICELAUNCHCONFIG":{
		"Type":"AWS::AutoScaling::LaunchConfiguration",
		"Metadata":{
			"AWS::CloudFormation::Init":{
				"config":{
					"files":{
						"c:\\Windows\\cwi\\wininit.params":{
							"content":{
								"Fn::Join":[
									"",
									[
										"[CE]\n",
										"stack=",
										{
											"Ref":"AWS::StackId"
										},
										"\n",
										"region=",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"CustPrefix=",
										{
											"Ref":"prefix"
										},
										"\n"
									]
								]
							}
						},
						"c:\\Windows\\Temp\\rename-system.ps1":{
							"source":{
								"Ref":"RenameSystemURL"
							}
						},
						"c:\\Windows\\Temp\\grains":{
							"content":{
								"Fn::Join":[
									"",
									[
										"HostedZone: ",
										{
											"Ref":"HostedZone"
										},
										"\n",
										"s3bucketname: ",
										{
											"Fn::Join":[
												"",
												[
													"kel-",
													{
														"Ref":"AccountName"
													},
													"-appdata-",
													{
														"Ref":"AWS::Region"
													}
												]
											]
										},
										"\n",
										"S3InitialPath: ",
										{
											"Ref":"S3InitialPath"
										},
										"\n",
										"S3Region: ",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"region: ",
										{
											"Ref":"AWS::Region"
										},
										"\n",
										"prefix: ",
										{
											"Ref":"prefix"
										},
										"\n",
										"AccountName: ",
										{
											"Ref":"AccountName"
										},
										"\n",
										"pillarroot: ",
										{
											"Ref":"pillarroot"
										},
										"\n",
										"role: ",
										{
											"Ref":"instancerole"
										},
										"-webservice\n"
									]
								]
							}
						},
						"c:\\Windows\\cwi\\hooks.d\\cfn-auto-reloader.conf":{
							"content":{
								"Fn::Join":[
									"",
									[
										"[cfn-auto-reloader-hook]\n",
										"triggers=post.update\n",
										"path=Resources.CE.Metadata.AWS::CloudFormation::Init\n",
										"action=cfn-init.exe -v -s ",
										{
											"Ref":"AWS::StackId"
										},
										" -r CE",
										" --region ",
										{
											"Ref":"AWS::Region"
										},
										"\n"
									]
								]
							}
						},
						"C:\\kelbc\\log\\initscript.log":{
							"content":"*****************initscript******************************"
						}
					},
					"commands":{
						"1-execute-rename-system":{
							"command":{
								"Fn::Join":[
									"",
									[
										"powershell.exe -ExecutionPolicy Unrestricted C:\\Windows\\Temp\\rename-system.ps1 -appOU IR -name MGMC-IID -iid -domain ",
										{
											"Ref":"DomainName"
										},
										" ",
										"-credentialsURL s3://kel-",
										{
											"Ref":"AccountName"
										},
										"-credentials-",
										{
											"Ref":"AWS::Region"
										},
										"/mingle/domain/domain-join-creds.json -reboot"
									]
								]
							},
							"ignoreErrors":"true",
							"waitAfterCompletion" : "forever"
						},
						"2-enable-start-codedeploy-agent":{
							"command":"powershell.exe -ExecutionPolicy Unrestricted -Command \" & { Set-Service codedeployagent -StartupType Automatic; Start-Service codedeployagent }\" "
						},
						"3-signal-success":{
							"command":{
								"Fn::Join":[
									"",
									[
										"cfn-signal.exe -e 0 \"",
										{
											"Fn::Base64":{
												"Ref":"CEWEBSERVICEWaitHandle"
											}
										},
										"\""
									]
								]
							},
							"waitAfterCompletion":"25"
						}
					}
				}
			}
		},
		"Properties":{
			"ImageId":{
				"Ref":"AMIID"
			},
			"SecurityGroups":[
				{
					"Ref":"defaultsg"
				},
				{
					"Ref":"outboundinternetsg"
				},
				{
					"Ref":"minglewebsg"
				}
			],
			"InstanceType":{
				"Ref":"CEType"
			},
			"EbsOptimized":"true",
			"KeyName":{
				"Ref":"KeyName"
			},
			"IamInstanceProfile":{
				"Ref":"CERootInstanceProfile"
			},
			"BlockDeviceMappings":[
				{
					"DeviceName":"/dev/sda1",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				},
				{
					"DeviceName":"xvdd",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				},
				{
					"DeviceName":"xvde",
					"Ebs":{
						"VolumeSize":"200",
						"VolumeType":"gp2"
					}
				}
			],
			"UserData":{
				"Fn::Base64":{
					"Fn::Join":[
						"",
						[
							"<powershell>\n",
							"cfn-init.exe -v -s ",
							{
								"Ref":"AWS::StackId"
							},
							" -r CEWEBSERVICELAUNCHCONFIG",
							" --region ",
							{
								"Ref":"AWS::Region"
							},
							"\n",
							"</powershell>"
						]
					]
				}
			}
		}
	},
	"CEWEBSERVICEWaitHandle":{
		"Type":"AWS::CloudFormation::WaitConditionHandle"
	},
	"CEWEBSERVICEWaitCondition":{
		"Type":"AWS::CloudFormation::WaitCondition",
		"DependsOn":"CEWEBSERVICESERVER",
		"Properties":{
			"Handle":{
				"Ref":"CEWEBSERVICEWaitHandle"
			},
			"Timeout":"7200",
			"Count":{
				"Ref":"CECapacity"
			}
		}
	},
	"ELBCEBRIDGE":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEBRIDGEName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"SSL:6443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEBRIDGE",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internet-facing",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"6443",
					"InstanceProtocol":"HTTPS",
					"SSLCertificateId":{"Fn::Join":["",["arn:aws:iam::",{"Ref":"AWS::AccountId"},":server-certificate/",{"Ref":"certificatename"}]]},
					"Protocol":"HTTPS"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"public"
				}
			]
		}
	},
	"ELBCEBRIDGER53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-bridge.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEBRIDGE",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCEIFS":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEIFSName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"SSL:3443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LBCookieStickinessPolicy":[
				{
					"CookieExpirationPeriod":"900",
					"PolicyName":"ELBCEIFScookiepolicy"
				}
			],
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEIFS",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internet-facing",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"3443",
					"InstanceProtocol":"HTTPS",
					"PolicyNames":[
						"ELBCEIFScookiepolicy"
					],
					"SSLCertificateId":{"Fn::Join":["",["arn:aws:iam::",{"Ref":"AWS::AccountId"},":server-certificate/",{"Ref":"certificatename"}]]},
					"Protocol":"HTTPS"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"public"
				}
			]
		}
	},
	"ELBCEIFSR53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-ifs.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEIFS",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCEPORTAL":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEPORTALName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"SSL:1443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEPORTAL",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internet-facing",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"1443",
					"InstanceProtocol":"HTTPS",
					"SSLCertificateId":{"Fn::Join":["",["arn:aws:iam::",{"Ref":"AWS::AccountId"},":server-certificate/",{"Ref":"certificatename"}]]},
					"Protocol":"HTTPS"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"public"
				}
			]
		}
	},
	"ELBCEPORTALR53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-portal.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEPORTAL",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCECOLLABO":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCECOLLABOName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"SSL:2443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCECOLLABO",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internet-facing",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"2443",
					"InstanceProtocol":"HTTPS",
					"SSLCertificateId":{"Fn::Join":["",["arn:aws:iam::",{"Ref":"AWS::AccountId"},":server-certificate/",{"Ref":"certificatename"}]]},
					"Protocol":"HTTPS"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"public"
				}
			]
		}
	},
	"ELBCECOLLABOR53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-collaboration.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCECOLLABO",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCEMINGLEPROV":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEMINGLEPROVName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"SSL:5443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEMINGLEPROV",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internet-facing",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"5443",
					"InstanceProtocol":"HTTPS",
					"SSLCertificateId":{"Fn::Join":["",["arn:aws:iam::",{"Ref":"AWS::AccountId"},":server-certificate/",{"Ref":"certificatename"}]]},
					"Protocol":"HTTPS"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"public"
				}
			]
		}
	},
	"ELBCEMINGLEPROVR53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-provisioningservice.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEMINGLEPROV",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCEWEBSERVPINGSERV":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEWEBSERVPINGSERVName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"TCP:2443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEWEBSERVPINGSERV",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internet-facing",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"2443",
					"InstanceProtocol":"TCP",
					"Protocol":"TCP"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"public"
				}
			]
		}
	},
	"ELBCEWEBSERVPINGSERVR53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-ifsservice.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEWEBSERVPINGSERV",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCEIFSAS":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEIFSASName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"TCP:1443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEIFSAS",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internal",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"1443",
					"InstanceProtocol":"TCP",
					"Protocol":"TCP"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"private"
				}
			]
		}
	},
	"ELBCEIFSASR53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-ifsas.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEIFSAS",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCEIFSSCIM":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEIFSSCIMName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"SSL:3443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEIFSSCIM",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internet-facing",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"3443",
					"InstanceProtocol":"HTTPS",
					"SSLCertificateId":{"Fn::Join":["",["arn:aws:iam::",{"Ref":"AWS::AccountId"},":server-certificate/",{"Ref":"certificatename"}]]},
					"Protocol":"HTTPS"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"public"
				}
			]
		}
	},
	"ELBCEIFSSCIMR53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-scim.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEIFSSCIM",
						"DNSName"
					]
				}
			]
		}
	},
	"ELBCEMINGLEWEBSERVICE":{
		"Type":"AWS::ElasticLoadBalancing::LoadBalancer",
		"Properties":{
			"AccessLoggingPolicy":{
				"EmitInterval":60,
				"Enabled":true,
				"S3BucketName":{
					"Fn::Join":[
						"",
						[
							"kel-",
							{
								"Ref":"AccountName"
							},
							"-elblogs-",
							{
								"Ref":"AWS::Region"
							}
						]
					]
				},
				"S3BucketPrefix":"ELBCEMINGLEWEBSERVICEName"
			},
			"CrossZone":true,
			"ConnectionDrainingPolicy":{
				"Enabled":"true",
				"Timeout":"60"
			},
			"HealthCheck":{
				"Target":{
					"Fn::Join":[
						"",
						[
							"SSL:4443"
						]
					]
				},
				"HealthyThreshold":"10",
				"UnhealthyThreshold":"10",
				"Interval":"66",
				"Timeout":"60"
			},
			"LoadBalancerName":{
				"Fn::Join":[
					"",
					[
						"ELBCEMINGLEWEBSERVICE",
						{
							"Ref":"elbrunno"
						}
					]
				]
			},
			"Scheme":"internal",
			"Listeners":[
				{
					"LoadBalancerPort":"443",
					"InstancePort":"4443",
					"InstanceProtocol":"HTTPS",
					"SSLCertificateId":{"Fn::Join":["",["arn:aws:iam::",{"Ref":"AWS::AccountId"},":server-certificate/",{"Ref":"certificatename"}]]},
					"Protocol":"HTTPS"
				}
			],
			"SecurityGroups":[
				{
					"Ref":"publicelbsecuritygroup"
				}
			],
			"Subnets":{
				"Ref":"PublicELBSubnets"
			},
			"Tags":[
				{
					"Key":"Network",
					"Value":"private"
				}
			]
		}
	},
	"ELBCEMINGLEWEBSERVICER53":{
		"Type":"AWS::Route53::RecordSet",
		"Properties":{
			"HostedZoneName":{
				"Ref":"HostedZone"
			},
			"Comment":"CNAME for CE.",
			"Name":{
				"Fn::Join":[
					"",
					[
						{
							"Ref":"prefix"
						},
						"-minglews.",
						{
							"Ref":"HostedZone"
						}
					]
				]
			},
			"Type":"CNAME",
			"TTL":"900",
			"ResourceRecords":[
				{
					"Fn::GetAtt":[
						"ELBCEMINGLEWEBSERVICE",
						"DNSName"
					]
				}
			]
		}
	},
	"CEWEBSERVICEAutoscaleUpPolicy":{
		"Type":"AWS::AutoScaling::ScalingPolicy",
		"Properties":{
			"AdjustmentType":"PercentChangeInCapacity",
			"AutoScalingGroupName":{
				"Ref":"CEWEBSERVICESERVER"
			},
			"Cooldown":"300",
			"ScalingAdjustment":"50"
		}
	},
	"CEWEBSERVICEAutoscaleDownPolicy":{
		"Type":"AWS::AutoScaling::ScalingPolicy",
		"Properties":{
			"AdjustmentType":"PercentChangeInCapacity",
			"AutoScalingGroupName":{
				"Ref":"CEWEBSERVICESERVER"
			},
			"Cooldown":"300",
			"ScalingAdjustment":"-33"
		}
	},
	"CEWEBSERVICECloudWatchCPUAlarmHigh":{
		"Type":"AWS::CloudWatch::Alarm",
		"Properties":{
			"AlarmDescription":"SNS Notification if CPU Util is Higher than 90% for 10 mins",
			"MetricName":"CPUUtilization",
			"Namespace":"AWS/EC2",
			"Statistic":"Average",
			"Period":"300",
			"EvaluationPeriods":"2",
			"Threshold":"90",
			"AlarmActions":[
				{
					"Ref":"CEWEBSERVICEAutoscaleUpPolicy"
				},
				{
					"Ref":"CESNSTopic"
				}
			],
			"Dimensions":[
				{
					"Name":"AutoScalingGroupName",
					"Value":{
						"Ref":"CEWEBSERVICESERVER"
					}
				}
			],
			"ComparisonOperator":"GreaterThanThreshold"
		}
	},
	"CEWEBSERVICECloudWatchCPUAlarmLow":{
		"Type":"AWS::CloudWatch::Alarm",
		"Properties":{
			"AlarmDescription":"SNS Notification if CPU Util is less than 70% for 10 mins",
			"MetricName":"CPUUtilization",
			"Namespace":"AWS/EC2",
			"Statistic":"Average",
			"Period":"300",
			"EvaluationPeriods":"2",
			"Threshold":"70",
			"AlarmActions":[
				{
					"Ref":"CEWEBSERVICEAutoscaleDownPolicy"
				},
				{
					"Ref":"CESNSTopic"
				}
			],
			"Dimensions":[
				{
					"Name":"AutoScalingGroupName",
					"Value":{
						"Ref":"CEWEBSERVICESERVER"
					}
				}
			],
			"ComparisonOperator":"LessThanThreshold"
		}
	}
},
"Outputs":{
	"CEPrimaryURL":{
		"Value":{
			"Fn::Join":[
				"",
				[
					{
						"Fn::Join":[
							"",
							[
								"https://"
							]
						]
					},
					{
						"Fn::Join":[
							"",
							[
								{
									"Ref":"prefix"
								}
							]
						]
					},
					{
						"Fn::Join":[
							"",
							[
								"."
							]
						]
					},
					{
						"Fn::Join":[
							"",
							[
								{
									"Ref":"HostedZone"
								}
							]
						]
					},
					{
						"Fn::Join":[
							"",
							[
								"/"
							]
						]
					}
				]
			]
		},
		"Description":"kel CE Main URL."
	},
	"CEBGSERVER":{
		"Value":{
			"Ref":"CEBGSERVER"
		}
	},
	"CEWEBUISERVER":{
		"Value":{
			"Ref":"CEWEBUISERVER"
		}
	},
	"CEWEBSERVICESERVER":{
		"Value":{
			"Ref":"CEWEBSERVICESERVER"
		}
	}
}
}

# CloudFormation powershell custommetric 

aws cloudwatch help
aws cloudwatch get-metric-statistics --generate-cli-skeleton
--------------------------------------------------disk size-------------------------------------------
$disk = Get-WmiObject Win32_LogicalDisk -ComputerName 'localhost' -Filter "DeviceID='c:'" |
Select-Object Size,FreeSpace
$disk.Size
$disk.FreeSpace

$SDKLibraryLocation = dir "C:\Program Files (x86)\AWS SDK for .NET\past-releases\Version-1" -Recurse -Filter "AWSSDK.dll"

### Create a MetricDatum .NET object
$Metric = New-Object -TypeName Amazon.CloudWatch.Model.MetricDatum
$Metric.Timestamp = [DateTime]::UtcNow
$Metric.MetricName = 'C-Drive-Free Space'
$Metric.Value = $disk.FreeSpace

### Write the metric data to the CloudWatch service
Write-CWMetricData -Namespace instance1 -MetricData $Metric
Write-host "Done"
-----------------Service------------------------------------------------------------------------------
$SDKLibraryLocation = dir "C:\Program Files (x86)\AWS SDK for .NET\past-releases\Version-1" -Recurse -Filter "AWSSDK.dll"
$s = Get-Service -Displayname "AVCTP service"
$s
$servicestatus = 0
if($s.Status -ne "Running")
{
$servicestatus = 0
}
else
{
$servicestatus = 1
}

$Metric = New-Object -TypeName Amazon.CloudWatch.Model.MetricDatum
$Metric.Timestamp = [DateTime]::UtcNow
$Metric.MetricName = 'Windows Service'
$Metric.Value = $servicestatus

### Write the metric data to the CloudWatch service
Write-CWMetricData -Namespace instance1 -MetricData $Metric
--------------------------------------------------------------------------------------------------

Cloud watch log agent(Linux) :

sudo yum install -y awslogs

Log Stream Vs Log Groups

Sequence of logging events  that share a common  source 
Ex : Single instance logging

Log group :
Collection of Logs from multiple servers.

For linux :

sudo cat /etc/awslogs/awscli.conf
sudo vi /etc/awslogs/awslogs.conf




---------------------
Cloud watch log agent(Linux) :

sudo yum install -y awslogs

Log Stream Vs Log Groups

Sequence of logging events  that share a common  source 
Ex : Single instance logging

Log group :
Collection of Logs from multiple servers.

For linux :

sudo cat /etc/awslogs/awscli.conf
sudo vi /etc/awslogs/awslogs.conf

Then restart
Sudo service awslogs restart
Add to boot strap  Sudo chkconfig awslogs on

# Devops training 
devops

aws
basic networking
VPC

OS linux



Server 
Ec2 --> RUn commands

databases

AWS Glue

Cloudformation template

monitoring


Logging


API Gateway

Lambda function

Ansible

Jenkins

Github

Containers(Kubernets)

Security

S3




# docker commands 
Commands: 

docker --version
docker ps --> list running containers
docker ps -a --> List All containers which are even stopped....
docker images  --> list of docker images...

For more examples to get more sample, type "dockersamples" in dockerhub search area...
----------------------------------------------------------

docker pull dockersamples/static-site
what is the diffrences between docker run vs docker pull??

Ans : Docker pull will only fetch the image. but docker run will search locally, if nor found locally  then search , fetch the 
images from docker hub & run the images. 

C:\Users\kumar>docker run dockersamples/static-site
Unable to find image 'dockersamples/static-site:latest' locally
latest: Pulling from dockersamples/static-site
fdd5d7827f33: Pull complete
a3ed95caeb02: Pull complete
716f7a5f3082: Pull complete
7b10f03a0309: Pull complete
aff3ab7e9c39: Pull complete
Digest: sha256:daa686c61d7d239b7977e72157997489db49f316b9b9af3909d9f10fd28b2dec
Status: Downloaded newer image for dockersamples/static-site:latest

docker run -d -p 8080:80 -p 8082:443 dockersamples/static-site
where 8080 is host port
where 80 --> container port...So to access the static application type http://localhost:8080
Ex:
C:\Users\kumar>docker run -d -p 8084:80 dockersamples/static-site
36f2dabe3819d73e61811796af89048f19770d838c3b8c7dc048d6c3927467b1

Basically when you run the docker with "docker run -d -p 8080:80 -p 8082:443 dockersamples/static-site", this acts like a 
temp storage...means the data will be deleted once the docker gets stopped....

-----------------------------------------------------

logout :

docker logout

Run the docker with mounting the volume.... 

-----------------------------------------------------
To stop the docker 

docker stop <imageID>
Ex : 
C:\Users\kumar>docker stop 36f2dabe3819

-----------------------------------------------------
Delete the docker image  

docker rm <imageID>


Ex : C:\Users\kumar>docker rmi -f 6981fcf96164

delete container when it is running, delete by force....

docker rm -f <containerid>
-------------------------------------------------------

To pull a particular image

Ex: for mysql

docker pull mysql

to pull particular version 5.6
docker pull mysql:5.6
-----------------------------------------------------------
to mount a volume to the container.....

docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=dheeraj -v D://docker:/var/lib/mysql mysql
where -e = env variables....and -v is volume...
---------------------------------------------------------------------------
This is important 
if you need to login to the container(like ssh for linux)

docker exec -it <containerid> bash

Ex : docker exec -it e8c9b9f1c0f8 bash

or docker exec -it e8c9b9f1c0f8 sh
----------------------------------------------------------------
to connect to the mysql which is a  container, type
mysql -u<root> -p<password>
Ex:
mysql -uroot -pdheeraj
----------------------------------------------------------
exit --> used to move away from containers...
------------------------------------------------------------
Docker Networking

if you try ifconfig, you should see docker 0 network in linux


Gets information of container information
docker inspect 9906df729e0f

the default networking for docker container is bridge...

If you need to establish connectivity between 2 containers
Ex : one container is frount end container & its need to connect to the second container which is myssql container...

then 

docker run --net=host -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=himanshu -v /home/himanshu/mysql:/var/lib/mysql mysql

where "--net=host" will act like localhost...

so in the application web.config, for DB connection, you can use localhost:<mysqlportnumber>..

Note : dont use the ipconfig , as it will dynamically change....

------------------------------------------------------------------------------------

how to create an Docker image
https://docs.docker.com/v17.09/engine/reference/builder/#from
what id dockerfile?

this file is mani fest file to create a docker image...

Learn about :
WORKDIR /home
RUN COMMAND1  
RUN COMMAND2  
MAINTAINER kumar  
EXPOSE 9000 
EXPOSE 9090  
COPY /home/test.sh /home1/test.sh  
ENV key1=value1 
COPY test.jar /home1/test.jar
WORKDIR /   CMD ['']





Ex:
---
From openjdk:latest
MAINTAINER kumar
EXPOSE 9000
EXPOSE 9090
CMD echo "hello"
----

please learn what is diffrences between entrypoint vs cmd in docker file.

save it as kumar.dockerfile in /usr/home

then

docker build -t <imagename>:v1 PATH_TO_DOCKERFILE
Ex : docker build -t kumarfirstimage:v1 /usr/home

where kumarfirstimage:v1  --> image name : version
--------------------------------------------------------------------------------
how to move the docker image to the docker HUB
docker login

enter the user & password of docker hub

docker tag <image name>:<version> <dockerreponame>/<imagename>:<version>
Ex : docker tag kumarfirstimage:v1 kumarrepo/kumarfirstimage:v1
docker push kumarrepo/kumarfirstimage:v1

-------------------------------

docker logs

sudo docker logs <containerid>
--------------------------
its yaml format...its like cloudformation template to create multiple dockers
docker compose
docker-compose up -d <path of docker compose file..>

how to http vs https in containers.....



# ECS 


Install Docker & AWS CLI

AWS Configure

docker pull nginx

Create a repo in ECR

(aws ecr get-login --no-include-email --region us-east-1)


docker login -u AWS -p eyJwYXlsb2FkIjoid0pzbmx0QWU0bENlbXhTV2pUT01GWm9MQU5odEhROGx2RFd2RUIzVk5IcENZeDc2KzBvUXdYSTVZazNNN3AwNmtYOG1RSFR4bCs4b2ZWOXhBb092VHhEL3Z0dUlOTUh4YlgrMmhXMDNpOVhqSFpaRjRyVmp4QklBTXVGNkNiTnFGNDJNL0JEbVFSeXpTeWpMZUh5czM4RC9qdjNxdnROZDdHMTE1bk1OVkplNGw5T2RUWS9OZVRJS0JhR2xBbTBoUEI0UThFUnlTUmViejUzNUQwdHA3bUZibmRka0d1cHhUOTQvSUVWR2dxZktGblRCbzh1NWFBaEdndm4yVi9mUS8vc1VLVUp5a0JUSXpXa3l1MVdCOU1NTXFhbjAwdHhqVmdqZUFyMkpjbFJaYlNoZHVOZHA0Ukp3MG9lQXR0TWkwYUJrUnZlVms1MFVxb0lTNm1jeC90aVZUSm1rTU9NRitTcWs5a0cyQU5zK253ZGRxUnV3OU1WeWV0V2kxOWRpVnRzaEtvd2F1OVhsNWxBNm1lbnZ4M1F0d1hwUldmSUxpakxudE4xMXBnLzY5aDFkbUxBVUxmWGVTS0JVbnZVZVFRZTEzUHZCTm1GU3htcXZHMzh2eGMrYUN6L2JTYW1UUUl6MFhHaVVIUlRyVzZuREFpQkVFVFFwSU5UanUwMmFGOCtHUTRFTVJEQ1g1T3BPYlY3YlFoeXQrVnhub2FhNzNmTlJOYklJMUsrVkErNGo2WEJyMGJna0oyOGFJOS9wSUg5UnJGMGpRZzBBaHNoTUY4WGFSVmZYYk9TWEtDTFRhUjIvc2pNTGduQ3l4d2lyVVMwKzZ1ZFk1QnRBdHJaNnJyZGdYQmQva3QzVTMwZEpyUFFFZkRlT2ZHajU3cFY2SWtpY0hSZGN1bTRnR3RCcXMraG41YXBvNVM3RkEvM2RpZDN3YVZsOGoxbjRSNDRwdUxjb1VZb29YM2dNK3VpQktwaXNOTU9HcDJycDJ3T1lsYW9QaHRMRzFlcDFTVEppUVRseUd6c2hzakFEV1RzS2l5NTdtQjExOUJ6SldPZDE1d3c1VUZYdVAzY3E4eGhqZ25pNGJhSVpNRmYvK1MrY3F0R09oeWVqWlpseW55bHE5anY3eTg2UlNxRWdyaFhPMU9SYTAvM3A5VGNNeUM4b3JJWUlrVVV1NkMwVXU4Vk5TQWtkMkxmTGR6VVVyNm1PRC9MNGdVVmZSS29tRHliS0lRdmxpaHg3eEdLNnhtbXNaWGwzVXhVWDl1ZTBEOTVkM1FraDgremhqV0F5ZzZ1SDVGUkFucjV6aUdCSlNoaE9kOWFMZXJEMEx3bFV1YWplYUZ0RjgxTWZxcVJmVHZFWjRhS0R2U2U1K0FScGovWFJiSUw2ZStMakl6TlFHR2VlYnNPRlhKM2l1T1NFZHZYWWppWEtRVWt1IiwiZGF0YWtleSI6IkFRRUJBSGh3bTBZYUlTSmVSdEptNW4xRzZ1cWVla1h1b1hYUGU1VUZjZTlScTgvMTR3QUFBSDR3ZkFZSktvWklodmNOQVFjR29HOHdiUUlCQURCb0Jna3Foa2lHOXcwQkJ3RXdIZ1lKWUlaSUFXVURCQUV1TUJFRURGOE5HeWR6U05rYjlwV214UUlCRUlBN0N1ZzBhdVlFNGdyaVVpZmZraEVKZGJlUlI2TmNxVytqRWYzNUxSZm80dXJpOStOZXRFa25JdUJuYUZnOVZZb0d4dFV3ZXN4eE1yOG1uZ0E9IiwidmVyc2lvbiI6IjIiLCJ0eXBlIjoiREFUQV9LRVkiLCJleHBpcmF0aW9uIjoxNTcwOTM2MjczfQ== https://416227743233.dkr.ecr.us-east-1.amazonaws.com



docker tag f949e7d76d63 416227743233.dkr.ecr.us-east-1.amazonaws.com/myecrrepo:mynginximage


docker push 416227743233.dkr.ecr.us-east-1.amazonaws.com/myecrrepo:mynginximage

image is pushed

now create cluster



Create Task defination..

Create Task...

# Kubernetes 
Kubernets will host a docker container with full autoscaling, logs, security & others....


borg is used in google & kubernets came from there...

refer this link for some container tools --> www.cncf.io

install this 


install kubectl
install virtualbox
https://www.virtualbox.org/wiki/Downloads
Change the exe name to virtualbox

install minikube
https://kubernetes.io/docs/tasks/tools/install-minikube/

Change the exe name to minikube
minikube start

or 

minikube start --disk 1g --cpus 2 --memory 2048

this will create a Virtual server in your laptop...

# kubernetes for aws in EC2 
1. install awscli

2. configure awscli

install kops https://github.com/kubernetes/kops/releases/tag/1.12.2

kops-windows-amd64


install kubectl 

Follow this document

https://medium.com/containermind/how-to-create-a-kubernetes-cluster-on-aws-in-few-minutes-89dda10354f4

Create a s3 bucket and enable versioning on this

Create 2 envirnment variables

export KOPS_CLUSTER_NAME=imesh.k8s.local
export KOPS_STATE_STORE=s3://${bucket_name}

PLease use set command

create secret --name imesh.k8s.local sshpublickey admin -i D:\id_rsa.pub

Create a cluster:

kops create cluster node-count=2 node-size=t2.medium zones=us-east-1a name=${KOPS_CLUSTER_NAME}

kops edit cluster --name ${KOPS_CLUSTER_NAME}

kops update cluster --name ${KOPS_CLUSTER_NAME} --yes

kops validate cluster

please wait for 5-10 mins..this will create 1 master & 2 nodes servers

Copy this yaml file & keep in safe location..

https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended/kubernetes-dashboard.yaml

name this yaml file as dashboard.yaml

Run :

kubectl apply -f d:\dashboard.yaml

this will install a dashboard in master server...


kops get secrets kube --type secret -oplaintext

kops get secrets admin --type secret -oplaintext

Note these 2 secret information...

kubectl cluster-info

https://<kubernetes-master-hostname>/ui --> Enter the ELB name


https://api-imesh-k8s-local-d8ok51-1738749934.us-east-1.elb.amazonaws.com/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/#!/overview?namespace=default

Enter 

user : admin

password is --> enter the token which is genarated

To delete the Cluster :

set set KOPS_STATE_STORE=s3://kbackuppublic
kops delete cluster --name imesh.k8s.local --yes

-----------------------------------------------------------------------------

KUBERNETS important resources
namespace

pod

service

deployment

replicasets

persistencyvolume

daemonset

stateful set
------------------------------------------------------------------------------------------------
Commands:

kubectl get nodes

kubectl get pods

TO create a deployment, please refer sample yaml file....Save it in d: drive with service.yaml
--------------------------------------
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas:  # tells deployment to run 2 pods matching the template
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80

-------------------------------------------------


kubectl apply -f <yaml files name> --> kubectl apply -f service.yaml

for deleting the deployment

kubectl delete -f app-nginx.yaml

kubectl get pods -l app=nginx


------------------------------------------------

Service discovery

if 2 services are running in same cluster, the service discovery is automatically...

if it running outside, you need to proivde all the details of endpoint...

Ref : https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
-------------------------------------------------------------------------
Namespace:


5 teams need to use the same cluster

divide the cluster into multiple logical unit...
kubectl get namespace

kubectl create namespace sales

kubectl get svc -n <namespace>


kubectl apply -f <yaml>

--------------------------------------

Namespace

5 teams need to use the same cluster

divide the cluster into multiple logical unit...


kubectl get namespace

kubectl create namespace sales

kubectl get svc -n <namespace>


kubectl apply -f <yaml>


------Storage---------------

persistent volume
persistent volume claim


create a yaml file for creating persistent volume

crete a foler in host path

kubectl get pv --> to get list of Persisted volume
kubectl get pvc --> persistedvolume claim

kubectl apply -f <yaml>

kubeectl describe pv <name>

Second create the persisted volume claim

create with the help of yaml

read about accessmodes like readwriteonce

then mount the volume to mysql container
---------------------------------------------------------config map

this is important

Add the config as envrinment and file...for file you need to mont then use configmap..

kind: configmap

diffrences between configmap vs secrets

best practice

create a secret & store the secret in config map & then use it...

----------------------------------------------------------------------

secrets

kind: secret

mount the secret..


------------------------------------------------------------------------

enabling dynamic provision persistent volumes which will create volume dynamically(on fly)...


for dynamic provision we need to use storageclass

https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/

persistentvolumeclaim

reclaim --> not to delete data..

-----------------------------------------------------------------------------------------


-----------------------------------------------------------------------------------------


Stateful set
used to deploy your stateful application...

this is important

this will not crete a random id for pods.

the pods will create like web-01, web-02, web-03

for stateless applications, use deployment
---------------------------------------------------
daemon set 

run monitoring agent in all the nodes...

this will create a new pod in all nodes & then collects the data. this will not install anything in the existing containers.



----------------------------------------------------


-------------------------------------------------
to limit the max memory of cpu for a pod...

resources:

 requests:

 memory

 cpu
-------------------------------------

assigning pods to nodes

i have 10 worker nodes, in it 5 have 32 gb & 5 have 8gb ...

if you need, you have to deploy application to specfic node, then we use this...

node selector

kubectl label --help


kubespray --> will help to convert kubernets 1.15 to new version....




---------------------------------------
rbac
role based access control...

https://kubernetes.io/docs/reference/access-authn-authz/rbac/

---------------------------------------------

RBAC

Role

role is providing access to the pods & others on kubernets API calls.

basic Roles has access to limited namespace...


cluster role has access to all namespaces


rolebinding and cluster binding

the process of binding a user to the role i called rolebinding

the process of binding a user to the role i called cluster binding














