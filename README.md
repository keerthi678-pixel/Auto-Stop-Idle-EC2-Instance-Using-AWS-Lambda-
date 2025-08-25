Objective 

Automatically stop an EC2 instance if its average CPU utilization remains below a defined threshold (e.g., 5%) for more than 30 minutes 

 

Lambda Function Code (Python) 

 Replace the INSTANCE_ID with your EC2 instance ID. 
 

3 . IAM Role Setup 

      Step-by-Step: 

 IAM Console → Roles. 

Locate the Lambda execution role  

Create inline policy. 

In JSON tab: 

 

  { 

  "Version": "2012-10-17", 

  "Statement": [ 

    { 

      "Effect": "Allow", 

      "Action": [ 

        "ec2:DescribeInstances", 

        "ec2:StopInstances", 

        "cloudwatch:GetMetricStatistics" 

      ], 

      "Resource": "*" 

    } 

  ] 

} 

 

4. Create CloudWatch Scheduled Rule (EventBridge) 

      Steps: 

 Amazon EventBridge > Scheduler. 

Click Create Schedule. 

Choose: 

Schedule type: Recurring 

Expression: rate (10 minutes) 

Target: 

Target type: AWS Lambda 

Function: Select your Lambda function. 

Click Create Schedule. 

 

 

    

In “Lambda Execution role” paste customized trust policy: 
{ 

  "Version": "2012-10-17", 

  "Statement": [ 

    { 

      "Effect": "Allow", 

      "Principal": { 

        "Service": [ 

          "lambda.amazonaws.com", 

          "scheduler.amazonaws.com" 

        ] 

      }, 

      "Action": "sts:AssumeRole" 

    } 

  ] 

} 
