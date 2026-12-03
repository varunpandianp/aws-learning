
# AWS Hands-on Practical: Monitor Classic Load Balancer Using Lambda and SNS

**Project:** Automated AWS Load Balancer Health Monitoring and Email Notification

**Level:** Junior Cloud & DevOps Engineer

**Services Used:**
- Amazon EC2
- Classic Load Balancer (CLB)
- AWS Lambda
- Amazon EventBridge Scheduler
- Amazon SNS
- AWS IAM
- Amazon CloudWatch

---

# 1. Project Objective

Build an automated monitoring system using AWS Lambda and SNS.

The objective is to monitor the health of EC2 instances registered behind an AWS Classic Load Balancer.

If the load balancer has zero healthy instances, Lambda should automatically publish an alert to an SNS topic.

SNS sends an email notification to the subscribed email address.

EventBridge Scheduler triggers Lambda every minute.

## Real-Time Use Case

Imagine an application is running behind a Classic Load Balancer.

The application has two EC2 instances:

- EC2 Instance 1
- EC2 Instance 2

If both instances become unhealthy, users may experience application downtime.

Instead of manually checking the load balancer, we automate the health check.

Lambda periodically checks the registered instances and sends an email alert when no healthy instances are available.

---

# 2. Architecture

```text
                 EventBridge Scheduler
                        |
                        |
                  Every 1 Minute
                        |
                        v
                   AWS Lambda
                 (Python Function)
                        |
                        |
            describe_instance_health()
                        |
                        v
              Classic Load Balancer
                        |
                        |
              Check Instance Health
                        |
                 +------+------+
                 |             |
                 v             v
            Healthy > 0    Healthy = 0
                 |             |
                 v             v
              No Alert     Amazon SNS
                               |
                               v
                         Email Notification
```

## Architecture Explanation

1. EventBridge Scheduler invokes Lambda every minute.
2. Lambda executes Python code.
3. Python uses the AWS SDK (Boto3).
4. Lambda calls the Elastic Load Balancing API.
5. The API returns the health information of registered instances.
6. Lambda counts instances in the `InService` state.
7. If the healthy count is zero, Lambda publishes an SNS notification.
8. SNS sends an email to subscribed users.

**Important:** This practical checks whether the CLB has any healthy registered instances. It does not independently verify application-level availability outside the load balancer's configured health checks.

---

# 3. AWS Services Used

| Service | Purpose |
|---|---|
| EC2 | Application instances |
| Classic Load Balancer | Distributes incoming traffic |
| Lambda | Executes health-check Python code |
| EventBridge Scheduler | Triggers Lambda periodically |
| SNS | Sends email notifications |
| IAM | Controls permissions |
| CloudWatch | Stores Lambda logs and metrics |

---

# 4. Prerequisites

Before starting, prepare:

- An AWS account.
- AWS Console access.
- An EC2 instance.
- A Classic Load Balancer.
- A valid email address.
- Basic Python knowledge.
- Basic understanding of IAM roles and policies.

## AWS Region

Example region:

```text
us-west-2
```

Make sure the EC2 instance, CLB, Lambda and SNS topic are in the same region for this practical.

---

# 5. Step 1 – Create EC2 Instance

1. Open AWS Console.
2. Search for EC2.
3. Click Launch Instance.
4. Enter instance name:

```text
clb-monitoring-server
```

5. Select Amazon Linux 2023.
6. Choose an appropriate instance type.
7. Select or create a key pair.
8. Configure the security group.
9. Launch the instance.

## Install Apache HTTP Server

Connect to the EC2 instance using SSH.

```bash
sudo dnf update -y
sudo dnf install httpd -y
```

Start Apache:

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

Create a test webpage:

```bash
echo "AWS CLB Monitoring Practical" | sudo tee /var/www/html/index.html
```

Check service status:

```bash
sudo systemctl status httpd
```

Test locally:

```bash
curl http://localhost
```

Make sure the instance security group permits the configured load balancer health-check traffic.

---

# 6. Step 2 – Create Classic Load Balancer

1. Open EC2 Console.
2. Select Load Balancers.
3. Click Create Load Balancer.
4. Select Classic Load Balancer.
5. Enter the name:

```text
clb-monitoring-demo
```

6. Select the appropriate VPC.
7. Configure listeners.
8. Configure the health check.
9. Register the EC2 instance.
10. Create the load balancer.

## Health Check Configuration

Example:

| Setting | Value |
|---|---|
| Ping Protocol | HTTP |
| Ping Port | 80 |
| Ping Path | / |
| Healthy Threshold | 2 |
| Unhealthy Threshold | 2 |
| Interval | 30 seconds |
| Timeout | 5 seconds |

These are example settings; adjust them according to your application.

## Verify Load Balancer Health

Open:

```text
EC2 → Load Balancers
```

Select the CLB.

Check the registered instance status.

Expected:

```text
Instance ID: i-xxxxxxxx
State: InService
```

Wait until the health check succeeds.

---

# 7. Step 3 – Create SNS Topic

SNS stands for Simple Notification Service.

It is a messaging service that allows AWS services to send notifications to subscribers.

Our Lambda function publishes messages to SNS.

SNS sends those messages to an email address.

## Create SNS Topic

1. Open AWS Console.
2. Search for SNS.
3. Select Topics.
4. Click Create topic.
5. Select Standard.
6. Enter:

```text
skoda-autoscalaing-practicals-01
```

7. Create topic.

## Copy Topic ARN

Example:

```text
arn:aws:sns:us-west-2:123456789012:skoda-autoscalaing-practicals-01
```

Replace the example account ID with your actual AWS account ID.

## Create Email Subscription

1. Open the SNS topic.
2. Click Create subscription.
3. Protocol: Email.
4. Endpoint: Your email address.
5. Create subscription.

Open your email inbox.

Click the SNS confirmation link.

Important: Until the subscription is confirmed, SNS will not deliver email notifications to that address.

---

# 8. Step 4 – Create IAM Role for Lambda

This is one of the most important parts of this practical.

Lambda needs permission to:

- Write logs to CloudWatch.
- Check Classic Load Balancer instance health.
- Publish notifications to SNS.

We create an IAM execution role.

## Create IAM Role

1. Open IAM.
2. Select Roles.
3. Click Create role.
4. Trusted entity type: AWS Service.
5. Select Lambda.
6. Click Next.

Attach:

```text
AWSLambdaBasicExecutionRole
```

This managed policy provides CloudWatch Logs permissions.

Create the role:

```text
Role Name:

lambda-clb-monitoring-role
```

## Add Custom Managed Policy

Create a custom policy named:

```text
CLB-SNS-Monitoring-Policy
```

JSON:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:DescribeInstanceHealth"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "sns:Publish"
            ],
            "Resource": "arn:aws:sns:us-west-2:123456789012:skoda-autoscalaing-practicals-01"
        }
    ]
}
```

Replace the account ID and topic ARN with your actual values.

Attach this policy to:

```text
lambda-clb-monitoring-role
```

## Why do we need this role?

Lambda is an AWS service.

It needs an identity to access other AWS services.

The IAM role provides that identity.

The attached permissions policy defines what Lambda can do.

Architecture:

```text
AWS Lambda
     |
     v
Lambda Execution Role
     |
     +-----------------------+
     |                       |
     v                       v
DescribeInstanceHealth    SNS Publish
     |                       |
     v                       v
Classic Load Balancer     SNS Topic
```

No permanent AWS access keys are required inside the Lambda function.

---

# 9. Step 5 – Create Lambda Function

1. Open AWS Console.
2. Search for Lambda.
3. Click Create function.
4. Select Author from scratch.

Configuration:

```text
Function Name:

lb-sns-trigger

Runtime:

Python 3.12

Architecture:

x86_64

Execution Role:

lambda-clb-monitoring-role
```

Select the IAM role created earlier.

Click Create function.

## Configure Environment Variables

Open:

```text
Lambda → Configuration → Environment variables
```

Add:

| Key | Value |
|---|---|
| CLB_NAME | clb-monitoring-demo |
| SNS_TOPIC_ARN | Your SNS Topic ARN |

Example:

```text
CLB_NAME=clb-monitoring-demo

SNS_TOPIC_ARN=arn:aws:sns:us-west-2:123456789012:skoda-autoscalaing-practicals-01
```

---

# 10. Step 6 – Lambda Python Code

Our Lambda function uses Boto3.

Boto3 is the AWS SDK for Python.

It allows Python applications to interact with AWS services.

The Lambda runtime includes Boto3, although production deployments should manage and test SDK dependencies explicitly when version control is important.

## Complete Python Code

```python
import boto3
import os

# AWS service clients
elb = boto3.client('elb')
sns = boto3.client('sns')

# Environment variables
CLB_NAME = os.environ['CLB_NAME']
SNS_TOPIC_ARN = os.environ['SNS_TOPIC_ARN']


def lambda_handler(event, context):

    print("Starting CLB health monitoring")

    # Get registered instance health
    response = elb.describe_instance_health(
        LoadBalancerName=CLB_NAME
    )

    instances = response['InstanceStates']

    print("Registered instance health:", instances)

    # Count healthy instances
    healthy_instances = [
        instance for instance in instances
        if instance['State'] == 'InService'
    ]

    healthy_count = len(healthy_instances)

    print("Healthy instances:", healthy_count)

    # No healthy instances
    if healthy_count == 0:

        message = (
            f"ALERT: No healthy instances found "
            f"in Classic Load Balancer {CLB_NAME}"
        )

        sns.publish(
            TopicArn=SNS_TOPIC_ARN,
            Subject="ALERT: CLB DOWN",
            Message=message
        )

        print("SNS notification sent")

        return {
            "statusCode": 200,
            "body": "No healthy instances. SNS alert published."
        }

    # Healthy instances available
    else:

        print("CLB is healthy")

        return {
            "statusCode": 200,
            "body": f"Healthy instances: {healthy_count}"
        }
```

Click Deploy.

## Explanation of Python Code

### Import Boto3

```python
import boto3
```

Boto3 is used to communicate with AWS APIs.

### Create ELB Client

```python
elb = boto3.client('elb')
```

The `elb` client is used for Classic Load Balancer API operations.

### Create SNS Client

```python
sns = boto3.client('sns')
```

This client publishes notifications.

### Check Instance Health

```python
response = elb.describe_instance_health(
    LoadBalancerName=CLB_NAME
)
```

This retrieves registered instance health information.

### Count Healthy Instances

```python
healthy_instances = [
    instance for instance in instances
    if instance['State'] == 'InService'
]
```

This selects instances currently in the `InService` state.

### Send SNS Notification

```python
sns.publish(
    TopicArn=SNS_TOPIC_ARN,
    Subject="ALERT: CLB DOWN",
    Message=message
)
```

Publishes the alert to the SNS topic.

SNS then delivers the message to confirmed email subscribers.

---

# 11. Step 7 – Test Lambda Function

Open:

```text
Lambda → Functions → lb-sns-trigger
```

Click Test.

Create a test event:

```json
{}
```

Click Test again.

## Expected Output – Healthy Instance

Example:

```json
{
    "statusCode": 200,
    "body": "Healthy instances: 1"
}
```

CloudWatch logs should show:

```text
Starting CLB health monitoring

Registered instance health:
[{'InstanceId': 'i-xxxxxxxx',
  'State': 'InService'}]

Healthy instances: 1

CLB is healthy
```

No SNS alert is published.

## Expected Output – No Healthy Instances

When there are zero registered healthy instances:

```json
{
    "statusCode": 200,
    "body": "No healthy instances. SNS alert published."
}
```

SNS email example:

```text
Subject: ALERT: CLB DOWN

ALERT: No healthy instances found
in Classic Load Balancer clb-monitoring-demo
```

Note: If the CLB has no registered instances, the health response can also contain an empty list. This implementation treats that as zero healthy instances.

---

# 12. Step 8 – Create EventBridge Scheduler

EventBridge Scheduler automatically invokes Lambda according to a schedule.

Our requirement:

Run Lambda every minute.

## Create Scheduler

1. Open AWS Console.
2. Search for EventBridge.
3. Select Scheduler.
4. Click Create schedule.

Configuration:

```text
Schedule Name:

clb-health-check-schedule

Schedule Pattern:

Recurring schedule

Rate-based schedule:

1 minute
```

Select:

```text
Target:

AWS Lambda Invoke

Lambda Function:

lb-sns-trigger
```

Input:

```json
{}
```

## Configure Execution Role

EventBridge Scheduler requires permission to invoke Lambda.

Create or select an execution role trusted by:

```text
scheduler.amazonaws.com
```

The role needs permission to invoke the specific Lambda function:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:us-west-2:123456789012:function:lb-sns-trigger"
        }
    ]
}
```

Create the schedule and enable it.

Important distinction:

The EventBridge Scheduler execution role is separate from the Lambda execution role.

EventBridge invokes Lambda.

Lambda assumes its own execution role to access ELB and SNS.

---

# 13. Step 9 – Verify Automated Monitoring

Once the schedule is enabled, wait for its next execution.

Check Lambda:

```text
Lambda → Monitor → View CloudWatch Logs
```

Check the log stream for:

```text
Starting CLB health monitoring

Healthy instances: 1

CLB is healthy
```

Check EventBridge Scheduler execution metrics and Lambda invocation metrics.

When no healthy instances are available, check the email inbox for the SNS notification.

---

# 14. Testing Scenarios

Perform these tests in a controlled environment.

| Test | Expected Result |
|---|---|
| EC2 healthy | Lambda reports healthy |
| EC2 stopped | Eventually becomes unhealthy |
| EC2 HTTP service stopped | Eventually becomes unhealthy |
| No registered instances | Lambda sends alert |
| SNS subscription unconfirmed | No email delivered |
| Lambda role missing SNS permission | AccessDenied error |
| Lambda role missing ELB permission | AccessDenied error |
| EventBridge schedule disabled | No scheduled invocations |

Important:

The load balancer needs time to detect an unhealthy instance according to its health-check interval and unhealthy threshold.

Do not expect an alert immediately after stopping Apache or EC2.

---

# 15. Important Troubleshooting

## Error 1: AccessDeniedException – SNS Publish

Example:

```text
AccessDeniedException:
User is not authorized to perform sns:Publish
```

Cause:

The Lambda execution role does not have SNS publish permission.

Solution:

Attach a policy allowing:

```json
{
    "Effect": "Allow",
    "Action": "sns:Publish",
    "Resource": "YOUR_SNS_TOPIC_ARN"
}
```

## Error 2: AccessDeniedException – ELB

Cause:

The Lambda role does not have permission to call:

```text
elasticloadbalancing:DescribeInstanceHealth
```

Solution:

Attach the required ELB permission to the Lambda execution role.

## Error 3: Lambda Not Triggered

Check:

- EventBridge schedule is enabled.
- Scheduler execution role has `lambda:InvokeFunction`.
- Lambda ARN is correct.
- Schedule is configured in the correct region.
- Scheduler execution history and CloudWatch metrics.

## Error 4: SNS Email Not Received

Check:

- Email subscription is confirmed.
- SNS topic ARN is correct.
- Lambda has `sns:Publish` permission.
- Email spam folder.
- SNS delivery status and CloudWatch metrics where configured.

## Error 5: DynamoDB GetItem AccessDeniedException

During our earlier troubleshooting, we encountered an error:

```text
AccessDeniedException:
An error occurred when calling GetItem
```

The reason was that the Lambda code contained a DynamoDB operation.

However, our original monitoring requirement did not require DynamoDB.

We only needed:

- ELB DescribeInstanceHealth
- SNS Publish
- CloudWatch Logs

Therefore, remove unnecessary DynamoDB code and dependencies rather than granting permissions for a service that the practical does not use.

---

# 16. Important IAM Concepts Learned

This practical demonstrates how IAM roles and policies work together.

## Lambda Execution Role

The Lambda function does not use an IAM user.

It assumes an execution role.

```text
Lambda Function
       |
       v
Lambda Execution Role
       |
       +----------------------+
       |                      |
       v                      v
ELB Describe Permission   SNS Publish Permission
       |                      |
       v                      v
Classic Load Balancer      SNS Topic
```

## EventBridge Scheduler Role

EventBridge Scheduler also needs an execution role.

```text
EventBridge Scheduler
          |
          v
Scheduler Execution Role
          |
          v
lambda:InvokeFunction
          |
          v
Lambda Function
```

There are two different roles because they perform two different jobs.

| Role | Purpose |
|---|---|
| Scheduler Execution Role | Invoke Lambda |
| Lambda Execution Role | Access ELB and SNS and write logs |

---

# 17. Security Best Practices

1. Follow the Principle of Least Privilege.
2. Do not store permanent AWS access keys in Lambda code.
3. Restrict SNS permissions to the required topic ARN.
4. Use separate execution roles for Scheduler and Lambda.
5. Monitor Lambda errors using CloudWatch.
6. Protect SNS topics from unauthorized publishing.
7. Use environment variables for configuration.
8. Avoid unnecessary IAM permissions.
9. Delete unused AWS resources after practice.
10. Keep production and development resources isolated.

---

# 18. Limitations and Production Improvements

The current implementation sends an alert on every scheduled execution while zero healthy instances remain.

For example, if the load balancer remains unhealthy for five minutes, it can send five emails.

This is acceptable for a basic learning exercise, but production monitoring should prevent duplicate notifications.

Possible improvements:

- Use DynamoDB to remember the previous health state.
- Send an alert only when the state changes from healthy to unhealthy.
- Send a recovery email when the load balancer becomes healthy again.
- Add an SNS notification for both DOWN and RECOVERED states.
- Add CloudWatch alarms and dashboards.
- Configure retries and a dead-letter queue for Scheduler delivery failures.
- Add alert deduplication and operational escalation.

DynamoDB is optional for this enhancement, not required for the original Lambda-to-SNS practical.

---

# 19. AWS Resource Cleanup

Important: AWS resources can generate charges.

After completing the practical, clean up resources you no longer need.

Suggested cleanup order:

1. Disable and delete EventBridge Scheduler.
2. Delete the Lambda function.
3. Delete the SNS subscription.
4. Delete the SNS topic.
5. Delete the Classic Load Balancer.
6. Terminate the EC2 instance.
7. Delete unused security groups and key pairs if appropriate.
8. Delete the Lambda execution role and Scheduler role if no longer used.
9. Delete custom IAM policies if no longer used.

Review all dependent resources before deletion.

Do not delete IAM roles or policies used by other applications.

---

# 20. Interview Questions

### Q1. Why do we use Lambda in this project?

Lambda executes the health-check code automatically without managing a dedicated server.

### Q2. Why do we use EventBridge Scheduler?

It invokes Lambda according to a defined schedule, in our case every minute.

### Q3. Why do we use SNS?

SNS distributes notifications to subscribers such as email addresses.

### Q4. Why does Lambda need an IAM role?

Lambda needs temporary AWS credentials and permissions to call ELB and SNS APIs.

### Q5. Why does EventBridge Scheduler need a separate IAM role?

Scheduler needs permission to invoke Lambda. Lambda needs different permissions to access ELB and SNS.

### Q6. What is Boto3?

Boto3 is the AWS SDK for Python. It allows Python code to interact with AWS services.

### Q7. Which API checks Classic Load Balancer instance health?

```python
elb.describe_instance_health()
```

### Q8. Which API sends SNS notifications?

```python
sns.publish()
```

### Q9. What happens when no healthy instances are found?

Lambda publishes an alert to the configured SNS topic.

### Q10. Why should we avoid hardcoded AWS access keys?

They create credential exposure and rotation risks. IAM roles provide temporary credentials instead.

---

# 21. Learning Outcomes

After completing this practical, I learned:

- How to create a Classic Load Balancer.
- How to configure EC2 health checks.
- How to create and configure an SNS topic.
- How to subscribe an email address to SNS.
- How to create Lambda execution roles.
- How to create custom IAM managed policies.
- How to use Boto3 inside Lambda.
- How to check ELB instance health.
- How to publish notifications using SNS.
- How to configure EventBridge Scheduler.
- How to troubleshoot IAM AccessDenied errors.
- How to monitor Lambda execution through CloudWatch.

---

# 22. Project Summary

**Project Name:** AWS Automated Classic Load Balancer Monitoring Using Lambda and SNS

**Trigger:** EventBridge Scheduler

**Execution:** AWS Lambda

**Language:** Python

**AWS SDK:** Boto3

**Monitoring Target:** Classic Load Balancer

**Notification Service:** Amazon SNS

**Notification Method:** Email

**Frequency:** Every 1 minute

**IAM:** Lambda Execution Role + Scheduler Execution Role

### Final Architecture

```text
EventBridge Scheduler
        |
        | Every 1 minute
        v
    AWS Lambda
        |
        | Boto3 API
        v
Classic Load Balancer
        |
        | Instance Health
        v
   Health Evaluation
        |
        | Zero Healthy Instances
        v
       Amazon SNS
        |
        v
   Email Notification
```

**Key Takeaway:**

This practical demonstrates how AWS monitoring, serverless computing, event scheduling, IAM permissions and automated notifications work together in a real-world DevOps environment.

---

**End of Practical Documentation**
