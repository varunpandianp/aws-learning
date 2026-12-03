
# AWS Lambda – Complete Study Notes

**Category:** AWS Cloud / DevOps / SRE  
**Service:** AWS Lambda  
**Language:** Python  
**Level:** Beginner to Intermediate

---

# 1. What is AWS Lambda?

AWS Lambda is a serverless compute service provided by Amazon Web Services (AWS).

It allows us to execute code without provisioning, managing, or maintaining servers.

In simple words:

- In EC2, we create and manage virtual servers.
- In Lambda, we upload our code and AWS executes it.
- AWS manages the underlying infrastructure.
- Lambda automatically scales according to incoming requests.
- We pay based on the number of requests and execution duration, subject to applicable pricing and free-tier limits.

### Example

Suppose we want to monitor EC2 instances every five minutes.

Traditional approach:

1. Create an EC2 instance.
2. Install Python.
3. Write a monitoring script.
4. Configure cron jobs.
5. Maintain the server.

Lambda approach:

1. Write a Python function.
2. Upload the code to Lambda.
3. Configure EventBridge Scheduler.
4. Lambda executes the function automatically.

No EC2 server is required to run the monitoring script.

---

# 2. What is Serverless?

Serverless does NOT mean there are no servers.

It means AWS manages the underlying infrastructure, operating systems, and execution environment.

We focus on writing application code instead of maintaining servers.

### Traditional architecture

Developer
|
v
EC2 Instance
|
v
Install Operating System
|
v
Install Python
|
v
Install Dependencies
|
v
Run Application
|
v
Maintain Server

### Serverless architecture

Developer
|
v
Write Python Code
|
v
Upload to AWS Lambda
|
v
Configure Trigger
|
v
AWS Executes Function
|
v
Return Result

### Serverless services in AWS

| Service | Purpose |
|---|---|
| Lambda | Serverless compute |
| S3 | Object storage |
| DynamoDB | Serverless NoSQL database |
| API Gateway | API management |
| EventBridge | Event scheduling and routing |
| SQS | Message queuing |
| SNS | Notifications and messaging |
| Step Functions | Workflow orchestration |
| Fargate | Serverless container compute |

---

# 3. Why Do We Need AWS Lambda?

Common reasons:

1. Automate repetitive AWS operations.
2. Execute scripts without maintaining EC2 servers.
3. Respond automatically to AWS events.
4. Build event-driven applications.
5. Process files uploaded to S3.
6. Monitor AWS resources.
7. Send automated notifications.
8. Build backend APIs.
9. Automate infrastructure operations.
10. Integrate multiple AWS services.

### Real-world example

You have 20 EC2 instances running in AWS.

You want to stop development instances every day at 10 PM.

Instead of maintaining a separate EC2 server to run a Python cron job:

EventBridge Scheduler
|
| Every day at 10 PM
v
AWS Lambda
|
| Python Boto3
v
EC2 API
|
v
Stop Development Instances

This is a common serverless automation pattern.

---

# 4. Specific Tasks Lambda Can Perform

These are important tasks for AWS DevOps and SRE engineers.

| Task | Lambda action |
|---|---|
| EC2 monitoring | Check EC2 instance states |
| EC2 automation | Start or stop instances |
| S3 automation | Process uploaded files |
| CloudWatch monitoring | Respond to alarms |
| SNS notifications | Send email alerts |
| EBS automation | Identify unattached volumes |
| EBS snapshots | Automate snapshot creation |
| RDS monitoring | Check database status |
| RDS automation | Start/stop supported instances |
| Load balancer monitoring | Check target health |
| IAM auditing | Identify risky configurations |
| Cost optimization | Identify idle resources |
| Security automation | Respond to security events |
| Backup automation | Schedule backup operations |
| Event processing | Process SQS messages |
| Infrastructure automation | Execute AWS API operations |

---

# 5. How AWS Lambda Works

Lambda follows an event-driven execution model.

### Execution flow

1. Developer creates a Lambda function.
2. Developer selects a runtime such as Python.
3. Developer writes the function handler.
4. Developer configures an IAM execution role.
5. An event source invokes Lambda.
6. Lambda executes the code.
7. Execution results and logs can be sent to CloudWatch.

### Example: S3 file processing

S3 Bucket
|
| File uploaded
v
S3 Event Notification
|
v
AWS Lambda
|
| Python Code
v
Process Uploaded File
|
v
CloudWatch Logs

---

# 6. Important Lambda Components

| Component | Explanation |
|---|---|
| Function | Your application code |
| Runtime | Environment that executes code |
| Handler | Entry point of your function |
| Trigger | Configuration that invokes Lambda |
| Execution role | IAM role used by Lambda |
| Environment variables | Configuration values |
| Layers | Shared libraries and dependencies |
| Memory | Memory allocated to execution |
| Timeout | Maximum execution duration |
| CloudWatch | Logs and monitoring |
| Concurrency | Number of executions running simultaneously |
| Version | Published immutable function snapshot |
| Alias | Named reference to a function version |

## 6.1 What is a Lambda Handler?

The handler is the entry point of your Lambda function.

Python example:

```python
def lambda_handler(event, context):

    print("Hello from AWS Lambda")

    return {
        "statusCode": 200,
        "body": "Lambda executed successfully"
    }
```

Explanation:

- lambda_handler = Function name.
- event = Incoming event information.
- context = Execution information provided by Lambda.
- return = Response returned by your function.

If the file is named:

lambda_function.py

Configure the handler as:

lambda_function.lambda_handler

## 6.2 What is Event?

An event contains information passed to the Lambda function.

Example:

```json
{
  "name": "Varun",
  "department": "DevOps"
}
```

Python:

```python
def lambda_handler(event, context):

    name = event.get("name")

    print(name)

    return {
        "message": "Event received successfully"
    }
```

## 6.3 What is Context?

Context provides information about the current invocation.

Examples:

- Function name
- Function version
- AWS request ID
- Remaining execution time
- Memory limit

Example:

```python
def lambda_handler(event, context):

    print(context.function_name)
    print(context.aws_request_id)
    print(context.memory_limit_in_mb)

    return "Success"
```

---

# 7. Lambda Triggers and Event Sources

A trigger is a configuration that starts the execution of a Lambda function.

| AWS service | Trigger example |
|---|---|
| S3 | Object uploaded |
| EventBridge | Scheduled execution |
| CloudWatch Alarms | Alarm state changes |
| SNS | New notification |
| SQS | New message |
| DynamoDB Streams | Table changes |
| API Gateway | HTTP request |
| Kinesis | Stream records |
| Cognito | Authentication events |

### Difference between Trigger and Event

- Event source: Service producing the event.
- Trigger: Configuration connecting the event source to Lambda.
- Event: Actual data passed to the function.
- Handler: Python function that processes the event.

### Example

S3 Bucket
|
| Upload image.jpg
v
S3 Event
|
v
Lambda Trigger
|
v
Python Handler
|
v
Process Image

---

# 8. IAM Role and Policy in Lambda

IMPORTANT INTERVIEW TOPIC

First understand the problem.

Suppose you create a Lambda function that needs to stop an EC2 instance.

Python code:

```python
import boto3

ec2 = boto3.client('ec2')

ec2.stop_instances(
    InstanceIds=['i-1234567890abcdef0']
)
```

Will this code work automatically?

NO.

Lambda needs permission to access EC2 and stop the instance.

This is why we use IAM roles and policies.

## 8.1 Why Does Lambda Need an IAM Role?

An IAM execution role provides temporary AWS credentials and permissions to the Lambda function.

It tells AWS:

"This Lambda function is allowed to perform these particular AWS operations."

Example:

Lambda Function
|
| Needs to stop EC2
v
IAM Execution Role
|
v
IAM Permission Policy
|
| ec2:StopInstances
v
Amazon EC2
|
v
Instance Stopped

## 8.2 What is an IAM Role?

An IAM role is an identity that an AWS service or authorized identity can assume to obtain temporary credentials.

In Lambda:

- Lambda is the trusted service.
- Lambda assumes the execution role.
- The execution role provides permissions.
- Lambda uses those permissions when executing Python code.

## 8.3 What is an IAM Policy?

An IAM policy is a JSON document defining what actions are allowed or denied on which AWS resources.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:StopInstances"
      ],
      "Resource": "*"
    }
  ]
}
```

Explanation:

| Field | Meaning |
|---|---|
| Version | Policy language version |
| Effect | Allow or Deny |
| Action | AWS API operations |
| Resource | AWS resources on which actions apply |

For production, scope permissions as narrowly as possible. Some EC2 describe operations require Resource "*".

## 8.4 What is a Trust Policy?

An IAM role contains two different policy concepts.

### 1. Trust policy

Defines WHO can assume the role.

Lambda trust policy example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Explanation:

- Principal = AWS Lambda service.
- Action = sts:AssumeRole.
- Effect = Allow.

Meaning: Lambda service is allowed to assume this role.

### 2. Permission policy

Defines WHAT the role can do after it is assumed.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances"
      ],
      "Resource": "*"
    }
  ]
}
```

## 8.5 Trust Policy vs Permission Policy

| Trust policy | Permission policy |
|---|---|
| Who can assume the role? | What can the role do? |
| Controls role assumption | Controls AWS API access |
| Contains Principal | Contains Action and Resource |
| Uses sts:AssumeRole | Uses service actions |
| Allows Lambda to assume role | Allows Lambda to access EC2, S3, etc. |

## 8.6 How to Attach Policies to Lambda Execution Role

Step-by-step practical:

1. Open AWS Console.
2. Search for IAM.
3. Select Roles.
4. Find your Lambda execution role.
5. Open the role.
6. Select Permissions.
7. Click Add permissions.
8. Select Attach policies.
9. Search for the required policy.
10. Select the policy and click Add permissions.

Examples:

| Policy | Purpose |
|---|---|
| AWSLambdaBasicExecutionRole | CloudWatch logging |
| AmazonS3ReadOnlyAccess | Read S3 resources |
| AmazonEC2ReadOnlyAccess | Read EC2 resources |
| AmazonDynamoDBReadOnlyAccess | Read DynamoDB |
| AWSLambdaSQSQueueExecutionRole | SQS event source permissions |

These are AWS-managed policies useful for learning. Prefer narrowly scoped custom policies in production.

## 8.7 How Does Lambda Receive AWS Credentials?

You do not need to hardcode AWS access keys in Python.

AWS automatically provides temporary credentials through the execution role.

Lambda Invocation
|
v
Lambda Service
|
v
Assumes IAM Execution Role
|
v
Temporary AWS Credentials
|
v
Python Boto3 SDK
|
v
AWS API Request

Example:

```python
import boto3

ec2 = boto3.client('ec2')

response = ec2.describe_instances()

print(response)
```

Boto3 automatically discovers Lambda execution role credentials.

Never store IAM access keys directly in Lambda Python code.

## 8.8 Execution Role vs Resource-Based Policy

Imagine:

- Lambda wants to read an S3 bucket.
- S3 wants to invoke Lambda when a file is uploaded.

These are different permission directions.

| Permission | Policy |
|---|---|
| Lambda reads S3 | Lambda execution role |
| Lambda writes to DynamoDB | Lambda execution role |
| Lambda publishes to SNS | Lambda execution role |
| S3 invokes Lambda | Lambda resource-based policy |
| EventBridge invokes Lambda | Lambda resource-based policy |

Remember:

Execution role = Lambda accessing other services.

Resource-based policy = Other services accessing Lambda.

## 8.9 IAM Permission Flow

Lambda needs to publish a message to SNS.

Lambda Function
|
v
Execution Role
|
v
SNS Publish Permission
|
v
Amazon SNS
|
v
Email Notification

Lambda needs to receive an invocation from EventBridge.

EventBridge
|
v
Lambda Resource-Based Policy
|
v
Lambda Function

Both permissions are important for different directions of communication.

---

# 9. Python Modules Used in AWS Lambda

Lambda supports Python runtimes and several useful Python libraries.

Python is particularly useful in AWS automation because of the Boto3 SDK.

## 9.1 Common Python Standard Library Modules

| Module | Purpose | Example use |
|---|---|---|
| json | JSON processing | Read event data |
| os | Environment variables | Read configuration |
| logging | Application logs | Debugging |
| datetime | Date and time | Scheduled operations |
| time | Time operations | Delays and measurements |
| re | Regular expressions | Validate strings |
| uuid | Unique identifiers | Generate IDs |
| csv | CSV processing | Process S3 CSV files |
| io | Input/output | Process file streams |
| urllib | HTTP requests | Call APIs |
| hashlib | Hashing | File integrity |
| base64 | Encoding | Process encoded payloads |
| decimal | Decimal arithmetic | Financial calculations |

## 9.2 Important Module: Boto3

MOST IMPORTANT FOR AWS DEVOPS

Boto3 is the AWS SDK for Python.

It allows Python code to communicate with AWS services.

Examples:

| Boto3 client | AWS service |
|---|---|
| boto3.client('ec2') | EC2 |
| boto3.client('s3') | S3 |
| boto3.client('iam') | IAM |
| boto3.client('sns') | SNS |
| boto3.client('sqs') | SQS |
| boto3.client('rds') | RDS |
| boto3.client('cloudwatch') | CloudWatch |
| boto3.client('elbv2') | Application/Network Load Balancer |
| boto3.client('lambda') | Lambda |
| boto3.client('dynamodb') | DynamoDB |
| boto3.client('events') | EventBridge |

Example:

```python
import boto3

ec2 = boto3.client('ec2')

response = ec2.describe_instances()

for reservation in response['Reservations']:

    for instance in reservation['Instances']:

        print(instance['InstanceId'])
        print(instance['State']['Name'])
```

## 9.3 Third-Party Python Packages

| Package | Purpose |
|---|---|
| requests | HTTP API requests |
| pandas | Data analysis |
| numpy | Numerical calculations |
| Pillow | Image processing |
| psycopg2 | PostgreSQL connectivity |
| PyMySQL | MySQL connectivity |
| cryptography | Cryptographic operations |
| PyYAML | YAML file processing |

Important: Third-party libraries are not automatically available just because you select Python as the Lambda runtime. Package them or provide them through a Lambda Layer or container image.

## 9.4 How to Install Python Dependencies

Example: Your Lambda function needs the requests package.

Project:

lambda-project/
|
|-- lambda_function.py
|
|-- requirements.txt

requirements.txt:

```text
requests
```

Install:

```bash
mkdir package

pip install -r requirements.txt -t package/
```

Copy your function:

```bash
cp lambda_function.py package/
```

Create ZIP:

```bash
cd package

zip -r ../lambda-deployment.zip .
```

Upload lambda-deployment.zip to Lambda.

For native dependencies such as psycopg2, build for a compatible Lambda Linux runtime and architecture.

## 9.5 What is a Lambda Layer?

A Lambda Layer is a reusable package containing libraries, dependencies, or shared files.

Example:

Lambda Function 1
|
v
Python Application
|
v
Requests Layer

Lambda Function 2
|
v
Python Application
|
v
Requests Layer

Both functions can reuse the same layer instead of separately packaging the dependency.

---

# 10. Hands-on Practical 1 – Create Your First Lambda Function

Objective: Create a Python Lambda function and execute it manually.

### Step 1: Create Lambda

1. Open AWS Console.
2. Search for Lambda.
3. Click Create function.
4. Select Author from scratch.
5. Function name: hello-world-lambda.
6. Runtime: Choose an available Python runtime.
7. Architecture: x86_64.
8. Permissions: Create a new role with basic Lambda permissions.
9. Click Create function.

### Step 2: Understand the IAM Role

AWS creates an execution role for your function.

It normally includes:

AWSLambdaBasicExecutionRole

This allows Lambda to write logs to CloudWatch Logs.

### Step 3: Add Python Code

Replace the default code:

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):

    logger.info("Lambda function started")

    name = event.get("name", "DevOps Engineer")

    response = {
        "statusCode": 200,
        "body": json.dumps({
            "message": f"Hello {name}",
            "status": "Success"
        })
    }

    return response
```

Click Deploy.

### Step 4: Test Lambda

1. Click Test.
2. Create a new test event.
3. Event name: test-event.
4. Enter:

```json
{
  "name": "Varun"
}
```

5. Click Save.
6. Click Test again.

Expected response:

```json
{
  "statusCode": 200,
  "body": "{\"message\": \"Hello Varun\", \"status\": \"Success\"}"
}
```

### Step 5: Check CloudWatch Logs

1. Open Monitor.
2. Click View CloudWatch logs.
3. Open the latest log stream.
4. Check the execution output.

You should see:

Lambda function started

Learning:

- Lambda function
- Python handler
- Event
- Context
- IAM execution role
- CloudWatch Logs

---

# 11. Hands-on Practical 2 – Lambda to Monitor EC2

Objective: Use Lambda and Boto3 to monitor EC2 instances.

### Architecture

EventBridge Scheduler
|
| Every 5 minutes
v
AWS Lambda
|
| Boto3
v
Amazon EC2
|
| DescribeInstances
v
Instance Details
|
v
CloudWatch Logs

### Step 1: Create Lambda Function

Function name:

ec2-monitor-lambda

Runtime: Python.

### Step 2: Configure IAM Permissions

Open the Lambda execution role.

Attach:

AmazonEC2ReadOnlyAccess

For production, replace this broad managed policy with a custom policy limited to the required EC2 describe actions.

### Step 3: Python Code

```python
import boto3
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

ec2 = boto3.client('ec2')

def lambda_handler(event, context):

    response = ec2.describe_instances()

    for reservation in response['Reservations']:

        for instance in reservation['Instances']:

            instance_id = instance['InstanceId']
            state = instance['State']['Name']

            logger.info(
                f"Instance ID: {instance_id}, State: {state}"
            )

    return {
        "statusCode": 200,
        "message": "EC2 monitoring completed"
    }
```

### Step 4: Deploy and Test

1. Click Deploy.
2. Click Test.
3. Execute the function.
4. Open CloudWatch Logs.
5. Verify EC2 instance IDs and states.

### Step 5: Configure EventBridge Scheduler

1. Open Amazon EventBridge.
2. Select Scheduler.
3. Click Create schedule.
4. Schedule name: ec2-monitor-schedule.
5. Select recurring schedule.
6. Choose rate-based schedule.
7. Set rate to 5 minutes.
8. Select AWS Lambda as target.
9. Select ec2-monitor-lambda.
10. Configure the scheduler execution role.
11. Create schedule.

Now Lambda runs automatically every five minutes.

Note: EventBridge Scheduler needs permission to invoke the target Lambda. Its execution role is separate from the Lambda execution role.

---

# 12. Hands-on Practical 3 – Lambda Sends SNS Email Notification

Objective: Monitor EC2 instances and send an email notification using SNS.

### Architecture

EventBridge
|
v
AWS Lambda
|
v
Check EC2 State
|
v
Amazon SNS
|
v
Email Notification

### Step 1: Create SNS Topic

1. Open SNS.
2. Select Topics.
3. Click Create topic.
4. Type: Standard.
5. Name: ec2-monitor-alerts.
6. Create topic.

### Step 2: Create Subscription

1. Open the SNS topic.
2. Click Create subscription.
3. Protocol: Email.
4. Enter your email address.
5. Create subscription.
6. Open your email and confirm the subscription.

### Step 3: Configure Lambda Permissions

Attach a custom permission policy to the Lambda execution role.

Replace account ID and region with your actual values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:ec2-monitor-alerts"
    }
  ]
}
```

### Step 4: Python Code

```python
import boto3
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

ec2 = boto3.client('ec2')
sns = boto3.client('sns')

SNS_TOPIC_ARN = (
    "arn:aws:sns:ap-south-1:123456789012:ec2-monitor-alerts"
)

def lambda_handler(event, context):

    response = ec2.describe_instances()

    for reservation in response['Reservations']:

        for instance in reservation['Instances']:

            instance_id = instance['InstanceId']
            state = instance['State']['Name']

            if state == 'stopped':

                message = (
                    f"EC2 Instance Alert\n"
                    f"Instance ID: {instance_id}\n"
                    f"State: {state}"
                )

                sns.publish(
                    TopicArn=SNS_TOPIC_ARN,
                    Subject="EC2 Instance Alert",
                    Message=message
                )

                logger.info(f"Alert sent for {instance_id}")

    return {
        "statusCode": 200,
        "message": "EC2 monitoring completed"
    }
```

Deploy and test.

If a stopped instance is found, SNS sends an email to the confirmed subscriber.

Note: This example sends an alert on every execution while an instance remains stopped. Production monitoring should include deduplication or state-change detection to avoid repeated notifications.

---

# 13. Lambda and EventBridge

EventBridge is used to schedule and route events.

Example:

Run Lambda every five minutes.

EventBridge Scheduler
|
| Every 5 minutes
v
AWS Lambda
|
v
Execute Python Script

Example schedule expression:

rate(5 minutes)

Other examples:

rate(1 minute)

rate(1 hour)

rate(1 day)

Cron expression example:

cron(0 22 * * ? *)

This runs daily at 22:00 UTC.

Important: EventBridge Scheduler uses UTC unless a timezone is configured. It supports time zones such as Asia/Kolkata.

---

# 14. Lambda Monitoring and Troubleshooting

Lambda integrates with Amazon CloudWatch.

| Monitoring feature | Purpose |
|---|---|
| CloudWatch Logs | Application logs |
| Invocations | Number of executions |
| Errors | Failed executions |
| Duration | Execution time |
| Throttles | Requests throttled |
| ConcurrentExecutions | Concurrent function executions |
| DeadLetterErrors | Failed delivery to configured DLQ |
| AWS X-Ray | Distributed tracing |

### Common Lambda Errors

| Error | Possible reason |
|---|---|
| AccessDeniedException | Missing IAM permission |
| Task timed out | Function exceeded timeout |
| Runtime.ImportModuleError | Missing Python package |
| ResourceNotFoundException | Incorrect resource identifier |
| InvalidParameterValueException | Invalid configuration |
| ThrottlingException | Concurrency or service limits |
| No module named package | Missing dependency |

### Important: Lambda and VPC

If Lambda needs to connect to a private RDS database:

Lambda Function
|
v
VPC Configuration
|
v
Private Subnet
|
v
Security Group
|
v
RDS Database

Lambda must be configured with appropriate VPC subnets and security groups.

Remember:

- Lambda does not need VPC configuration just to access public AWS service APIs.
- Lambda connected to private subnets does not automatically get internet access.
- Configure NAT or suitable VPC endpoints where needed.
- Security groups must allow the necessary database traffic.

---

# 15. Lambda Limitations and Important Concepts

| Concept | Explanation |
|---|---|
| Maximum execution time | 15 minutes for standard invocations |
| Memory | 128 MB to 10,240 MB |
| Temporary storage | Configurable /tmp storage |
| Execution model | Event-driven |
| Scaling | Automatically scales subject to concurrency limits |
| State | Execution environments should not be treated as persistent storage |
| Deployment | ZIP package or container image |
| Runtime | Supported managed or custom runtime |

Important:

Lambda is not a replacement for every EC2 workload.

Use EC2 or another suitable compute service for applications that need continuous processes, specialized operating-system control, or execution beyond Lambda's limits.

---

# 16. Lambda vs EC2 vs ECS Fargate

| Feature | Lambda | EC2 | ECS Fargate |
|---|---|---|---|
| Server management | AWS | Customer | AWS |
| Execution | Event/function based | Continuous or scheduled | Container based |
| Scaling | Automatic | Configure/manage | Service autoscaling |
| Infrastructure | Serverless | Virtual machine | Serverless containers |
| Billing | Requests and duration | Instance usage | vCPU and memory |
| Best use | Automation and events | Full server control | Containerized workloads |

---

# 17. Lambda Security Best Practices

1. Follow least-privilege IAM permissions.
2. Never hardcode AWS credentials.
3. Store sensitive information in AWS Secrets Manager or Systems Manager Parameter Store.
4. Use environment variables for non-secret configuration.
5. Enable CloudWatch logging.
6. Configure appropriate timeout and memory.
7. Avoid unnecessary VPC access.
8. Validate incoming event data.
9. Handle exceptions properly.
10. Monitor execution errors and throttling.
11. Use versions and aliases for controlled deployments.
12. Keep dependencies and runtimes updated.
13. Configure appropriate retry and dead-letter handling.
14. Avoid logging passwords, tokens, or sensitive information.

---

# 18. AWS Lambda Commands – AWS CLI

### List Lambda Functions

```bash
aws lambda list-functions
```

### Get Function Configuration

```bash
aws lambda get-function-configuration \
  --function-name hello-world-lambda
```

### Invoke Lambda

```bash
aws lambda invoke \
  --function-name hello-world-lambda \
  --payload '{"name":"Varun"}' \
  --cli-binary-format raw-in-base64-out \
  response.json
```

### View Response

```bash
cat response.json
```

### Update Function Code

```bash
aws lambda update-function-code \
  --function-name hello-world-lambda \
  --zip-file fileb://lambda-deployment.zip
```

### Delete Function

```bash
aws lambda delete-function \
  --function-name hello-world-lambda
```

### Get Function Information

```bash
aws lambda get-function \
  --function-name hello-world-lambda
```

---

# 19. AWS Lambda Interview Questions and Answers

### Q1. What is AWS Lambda?

AWS Lambda is a serverless compute service that executes code in response to events without requiring customers to manage servers.

### Q2. What is Serverless?

Serverless means the cloud provider manages the underlying infrastructure while developers focus on application code.

### Q3. Why does Lambda need an IAM role?

The execution role provides Lambda with temporary credentials and permissions to access AWS services.

### Q4. What is an Execution Role?

An IAM role that Lambda assumes during execution to obtain the permissions needed by the function.

### Q5. What is a Trust Policy?

A policy defining which principal can assume an IAM role. For Lambda, the trusted service is lambda.amazonaws.com.

### Q6. What is a Permission Policy?

A policy defining allowed or denied AWS actions on resources.

### Q7. Difference between Execution Role and Resource-Based Policy?

An execution role controls what Lambda can access.

A resource-based policy controls who can invoke or access the Lambda function.

### Q8. What is a Lambda Trigger?

An event source configuration that invokes Lambda when an event occurs.

### Q9. Can Lambda Access EC2?

Yes. Lambda can access EC2 APIs through Boto3 when its execution role has the required permissions.

### Q10. What is Boto3?

Boto3 is the AWS SDK for Python, used to interact with AWS services programmatically.

### Q11. What is a Lambda Layer?

A reusable package containing shared libraries, dependencies, or other files.

### Q12. How Does Lambda Execute Automatically?

Using event sources such as EventBridge, S3, SNS, and SQS.

### Q13. Where Can You See Lambda Execution Logs?

Amazon CloudWatch Logs.

### Q14. What Happens if Lambda Does Not Have EC2 Permissions?

The EC2 API request can fail with AccessDeniedException.

### Q15. Does Lambda Need an EC2 Instance?

No. AWS manages the execution infrastructure.

### Q16. What is Lambda Concurrency?

The number of Lambda function invocations running at the same time.

### Q17. What is Lambda Timeout?

The maximum time allowed for a Lambda invocation before AWS terminates it.

### Q18. What is the Difference Between EventBridge and Lambda?

EventBridge handles event routing and scheduling. Lambda executes application code in response to those events.

### Q19. Can Lambda Connect to RDS?

Yes. Lambda can connect to RDS using appropriate network configuration, security groups, credentials, and database connectivity.

### Q20. Can Lambda Execute Docker Containers?

Yes. Lambda supports container image deployment packages, subject to Lambda container image requirements.

---

# 20. DevOps Learning Roadmap – Lambda Practicals

Complete these practicals in order.

- [ ] Create Hello World Lambda using Python.
- [ ] Understand handler, event and context.
- [ ] Create IAM execution role manually.
- [ ] Attach AWSLambdaBasicExecutionRole.
- [ ] Create custom IAM policy for EC2.
- [ ] Monitor EC2 using Boto3.
- [ ] Start and stop EC2 using Lambda.
- [ ] Create SNS email notification.
- [ ] Configure EventBridge Scheduler.
- [ ] Create S3 upload-triggered Lambda.
- [ ] Create Lambda with API Gateway.
- [ ] Connect Lambda to private RDS.
- [ ] Deploy Lambda using AWS CLI.
- [ ] Package Python dependencies.
- [ ] Create and use Lambda Layers.
- [ ] Monitor errors and metrics in CloudWatch.

---

# 21. Quick Revision – Remember These Concepts

| Question | Answer |
|---|---|
| What executes the code? | Lambda runtime |
| What starts execution? | Event / trigger |
| What processes the event? | Handler |
| What gives AWS permissions? | Execution role |
| What defines permissions? | IAM policy |
| Who can assume the role? | Trust policy |
| Who can invoke Lambda? | Authorized principal through invocation permissions |
| Python AWS SDK? | Boto3 |
| Where are logs stored? | CloudWatch Logs |
| Reusable dependencies? | Lambda Layers |
| Scheduled execution? | EventBridge Scheduler |
| Email notification? | SNS |
| What manages infrastructure? | AWS |
| Maximum standard execution time? | 15 minutes |
| What is serverless? | No customer-managed server infrastructure |

---

# 22. Official AWS Documentation

1. AWS Lambda:
   https://docs.aws.amazon.com/lambda/latest/dg/welcome.html

2. How Lambda Works:
   https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-env.html

3. Lambda Execution Roles:
   https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html

4. Python Lambda Functions:
   https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html

5. Lambda Layers:
   https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html

6. Lambda with EventBridge:
   https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge.html

7. Lambda Monitoring:
   https://docs.aws.amazon.com/lambda/latest/dg/monitoring-functions.html

8. Boto3 Documentation:
   https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

---

# 23. Final Learning Summary

For AWS DevOps and SRE engineering, concentrate especially on:

1. Lambda + Python
2. Lambda + Boto3
3. Lambda + IAM
4. Lambda + EventBridge
5. Lambda + SNS
6. Lambda + S3
7. Lambda + CloudWatch
8. Lambda + API Gateway
9. Lambda + RDS
10. Lambda + VPC

These combinations are useful in real-world cloud automation and SRE operations.

IMPORTANT CONCEPT TO MASTER:

Understand why Lambda needs an execution role, why the role needs a permission policy, and why another AWS service needs invocation permission.

Once you understand these three permission concepts, AWS Lambda and IAM integration becomes much easier.

---

**End of AWS Lambda Study Notes**
