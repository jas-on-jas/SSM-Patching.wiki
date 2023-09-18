# SSM Patching (Windows)

###   Automating installation and updating of the SSM Agent using State Manager; Create a custom association document
1. Open the AWS Management Console.
2. Navigate to AWS Systems Manager.
3. In the left navigation pane, choose "State Manager."
4. Click "Create association" to create a new association.
5. In the "Create Association" wizard, choose "Custom association."
6. Configure the association details, including the targets (instances) and the schedule for updates.
7. In the "Association document details" section, create a JSON document specifying the steps required for SSM Agent installation and update.
8. Review and create the association.

###   Updating Patch Baselines
1. In the AWS Management Console, navigate to AWS Systems Manager.
2. In the left navigation pane, choose "Patch Manager."
3. Click "Patch baselines" to view available baselines.
4. You can customize an existing baseline or create a new one.
5. In the baseline configuration, select "Edit patch groups" and add relevant instances to the patch group.
6. Scroll down to the "Approval rules" section.
7. Click "Create approval rule" to set up a rule for automatically approving patches.
8. In the approval rule configuration, you can specify criteria for approval, including classification, severity, etc.
9. Save the approval rule.

###  Setting up to receive notifications when new patches are released in Patch Baselines
1. In the AWS Management Console, navigate to Amazon SNS.
2. Create a new topic for patch notifications.
3. Configure the topic to send notifications via email, SMS, or even a webhook.
4. Go back to your Patch Baseline in Systems Manager.
5. In the baseline's configuration, under "Approval rules," set up notifications to the SNS topic you created.

###  SSM Run Command and kicking off patching 
1. In AWS Systems Manager, navigate to "Run Command."
2. Click "Run a command."
3. In the "Command document" list, choose "AWS-RunPatchBaseline" for patching.
4. Select the instances or patch groups you want to target.
5. Configure any additional parameters, if necessary.
6. Run the command.

###  Monitoring patches and notifications  
1. In the AWS Management Console, navigate to AWS Systems Manager.
2. Go to "Patch Manager" and select "Patch compliance."
3. Here, you can see the compliance status of your instances.
4. To set up notifications, go to the SNS topic you created earlier for patch notifications.
5. Add subscriptions for your team, like Slack webhooks or email addresses.
6. Whenever there's a compliance change, SSM will send notifications to the subscribed endpoints.

###  SSM Association Compliance  
1. In AWS Systems Manager, navigate to "Compliance" under "Patch Manager."
2. You can view the compliance status of your instances here.
3. For detailed reports, go to "Create an association compliance report."
4. Configure the report details, including the association ID and compliance type.
5. Generate the report.

###  Automating instance reboots  
1. In the AWS Management Console, navigate to AWS Systems Manager.
2. Go to "Run Command."
3. Choose "Run a command."
4. Select the instances that need a reboot.
5. Choose "AWS-RunPowerShellScript" as the command document.
6. In the command parameters, use PowerShell to schedule a reboot. For example: Restart-Computer -Force -Wait
7. Run the command.

###  SSM Automation for rollback in case a patch goes awry
1. In AWS Systems Manager, go to "Automation."
2. Click "Execute automation."
3. Select the desired automation document, like "AWS-RollbackPatch."
4. Specify the targets (instances) affected by the problematic patch.
5. Configure any additional parameters required for the rollback.
6. Run the automation.

###  Create maintenance windows for scheduled patching to minimize disruption
1. In AWS Systems Manager, go to "Maintenance Windows."
2. Click "Create maintenance window."
3. Configure the maintenance window settings, including the schedule, duration, and targets (instances).
4. Add tasks to the maintenance window, specifying which patches to install and when.
5. Save and activate the maintenance window.

###  Patch approval process: Set up rules to ensure patches are tested before production deployment
1. In AWS Systems Manager, go to "Patch Manager."
2. Configure patch baselines as we discussed earlier.
3. In the "Approval rules" section, set up a manual approval rule.
4. Specify the approval process, such as involving a designated team member or using SNS for notification.
5. Approve patches once they've been tested and are ready for production.

###  Address reporting and compliance auditing
1. In AWS Systems Manager, navigate to "Compliance" under "Patch Manager."
2. Use predefined or custom filters to generate compliance reports.
3. Schedule reports to run at regular intervals.
4. Configure SNS notifications to alert you when compliance status changes.
5. Use AWS CloudWatch Events to trigger additional actions based on compliance changes.

###  Automating Patch Scheduling  <br> AWS Lambda Function Setup:
- Log in to the AWS Management Console.
- Navigate to Lambda and create a new function.
- Choose "Author from scratch" and configure the basic settings.
- In the function code, use the AWS SDK to interact with Systems Manager Patch Manager. You can use the boto3 library for Python scripts.
- Define the necessary IAM role with permissions for Systems Manager.

###  CloudWatch Events Rule:  
- Go to CloudWatch in the AWS Management Console.
- Create a new rule.
- Choose "Event Source" as "Event Source Type" and select "Event Source Name."
- Configure the event schedule using cron expressions or rate expressions, depending on your desired frequency.

###  Lambda Function Trigger:  
- In the CloudWatch Events rule configuration, add a target.
- Select the Lambda function you created earlier.
- Configure the input parameters if needed.

###  Patch Baseline and Target Instances:  
- Define your patch baseline in Systems Manager Patch Manager. This includes specifying the patches to apply.
- Ensure your instances are tagged appropriately or organized in Systems Manager groups based on criteria like environment or application.

###  Scheduling Tasks:  
- In your Lambda function code, use the AWS SDK to create patching tasks.
- Ensure that maintenance windows and prerequisites are met based on your defined schedule.

###  Automating Compliance Checks <br> Lambda Function Development:
- Create a new Lambda function or use an existing one.
- In the function code, utilize the AWS SDK to scan Systems Manager compliance data.

###  Scheduled Execution:  
- Configure the CloudWatch Events rule, similar to patch scheduling, to trigger the Lambda function periodically.

###  Check for Compliance:  
- In your Lambda code, use the AWS SDK to check for compliance across instances.
- Implement logic to identify non-compliant instances based on your compliance rules.

  Triggering Notifications:  
- Set up notification mechanisms within your Lambda function.
- Use AWS SNS for sending notifications via email, SMS, or webhooks.

####  Automating Compliance Checks <br> Lambda Function Development <br> Create a New Lambda Function:
- Log in to the AWS Management Console.
- Navigate to Lambda.
- Click "Create Function."
- Choose "Author from scratch."
- Configure the basic settings:
  -   Function Name: Give your function a unique name (e.g., "ComplianceChecker").
  -   Runtime: Select a runtime compatible with your code (e.g., Python 3.8).
  -   Execution Role: Create a new role with the necessary permissions to interact with AWS Systems Manager, such as AWSLambda\_FullAccess and AmazonSSMReadOnlyAccess

###  Function Code <br> Write Code to Scan Systems Manager Compliance Data:


- Inside your Lambda function code, use the Boto3 library to interact with AWS services.

| 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 | import boto3import datetimeimport loggingimport osimport requestsimport botocore # Specify the Parameter names for PatchGroup and Slack Webhook URL in Parameter StorePATCH\_GROUP\_PARAMETER\_NAME = '/MyApp/PatchGroup'# Adjust this to your Parameter nameSLACK\_WEBHOOK\_URL\_PARAMETER\_NAME = '/MyApp/SlackWebhookURL'# Adjust this to your Parameter nameERROR\_SLACK\_WEBHOOK\_URL\_PARAMETER\_NAME = '/MyApp/ErrorSlackWebhookURL'# Adjust this to your Parameter name # Initialize logginglogger = logging.getLogger()logger.setLevel(logging.INFO) def get\_parameter(parameter\_name):"""Retrieve a parameter value from AWS Systems Manager Parameter Store. Args:parameter\_name (str): The name of the parameter to retrieve. Returns:str: The value of the parameter. Raises:botocore.exceptions.ClientError: If there is an error in retrieving the parameter."""try:# Initialize AWS SSM client with the region from environment variablesssm = boto3.client("ssm", region\_name=os.environ.get("AWS\_REGION")) # Retrieve the parameter value from Parameter Storeresponse = ssm.get\_parameter(Name=parameter\_name, WithDecryption=True)return response["Parameter"]["Value"]except botocore.exceptions.ClientError as e:if e.response['Error']['Code'] == 'ParameterNotFound':logger.error(f"Parameter {parameter\_name} not found in Parameter Store.")else:logger.error(f"Error in get\_parameter: {e}")raise def get\_instance\_details(instance\_id):"""Retrieve instance details including the OS name and version. Args:instance\_id (str): The ID of the EC2 instance. Returns:tuple: A tuple containing the OS name and version."""try:# Initialize EC2 client with the region from environment variablesec2 = boto3.client("ec2", region\_name=os.environ.get("AWS\_REGION")) # Describe the instanceresponse = ec2.describe\_instances(InstanceIds=[instance\_id]) # Extract the OS name and versionos\_name = response["Reservations"][0]["Instances"][0]["PlatformDetails"]["Platform"]os\_version = response["Reservations"][0]["Instances"][0]["PlatformDetails"]["PlatformVersion"] return os\_name, os\_versionexcept botocore.exceptions.ClientError as e:logger.error(f"Error in get\_instance\_details: {e}")raise def scan\_compliance(patch\_group):"""Scan instance patch compliance for a specified PatchGroup. Args:patch\_group (str): The PatchGroup to scan. Returns:list: A list of non-compliant instance IDs.dict: A dictionary of instance IDs mapped to patch details."""try:# Get patch compliance summary using PatchGroup from Parameter Storessm = boto3.client("ssm", region\_name=os.environ.get("AWS\_REGION"))compliance = ssm.describe\_instance\_patch\_states(Filters=[{"Key": "PatchGroup",# AWS Systems Manager Patch Manager Patch Group"Values": [patch\_group],},]) # Check if there are non-compliant instancesnon\_compliant\_instances = []patch\_info = {}for instance in compliance["InstancePatchStates"]:if instance["PatchStatus"] != "COMPLIANT":instance\_id = instance["InstanceId"]os\_name, os\_version = get\_instance\_details(instance\_id)non\_compliant\_instances.append(instance\_id)patch\_info[instance\_id] = {"MissingCount": instance["MissingCount"], "OSName": os\_name, "OSVersion": os\_version} # Include the missing patches for this instancepatch\_info[instance\_id]["MissingPatches"] = [(f"Patch{i}", severity) for i, severity in enumerate(["Critical", "High", "Medium", "Low"][:instance["MissingCount"]])] return non\_compliant\_instances, patch\_infoexcept botocore.exceptions.ClientError as e:logger.error(f"Error in scan\_compliance: {e}")raise def notify\_compliance\_changes(slack\_webhook\_url, error\_slack\_webhook\_url, non\_compliant\_instances, patch\_info):"""Notify compliance changes to Slack via webhook. Args:slack\_webhook\_url (str): The Slack webhook URL.error\_slack\_webhook\_url (str): The Slack webhook URL for error alerts.non\_compliant\_instances (list): A list of non-compliant instance IDs.patch\_info (dict): A dictionary of instance IDs mapped to patch details."""try:# Prepare notification messagesnotification\_message = f"Timestamp: {datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n\n" # Prepare messages for non-compliant instancesif non\_compliant\_instances:notification\_message += "Non-Compliant Systems:\n"for instance\_id in non\_compliant\_instances:os\_name = patch\_info[instance\_id]["OSName"]os\_version = patch\_info[instance\_id]["OSVersion"]missing\_count = patch\_info[instance\_id]["MissingCount"]notification\_message += f"{instance\_id}({os\_name} {os\_version})\n"notification\_message += f"Missing Patches: {missing\_count} / Patch Severity: High\n" # Include the missing patches for this instancefor patch\_num, severity in patch\_info[instance\_id]["MissingPatches"]:notification\_message += f"Patch{patch\_num}: {severity}\n" notification\_message += "\n" else:notification\_message += "All Systems are Compliant.\n" # Send messages to Slack via webhookheaders = {'Content-type': 'application/json'}data = {'text': notification\_message} # Send notifications to the appropriate Slack roomsresponse = requests.post(slack\_webhook\_url, json=data, headers=headers) # Check for successful Slack message deliveryif response.status\_code == 200:logger.info("Notifications sent successfully to Slack.")else:logger.error(f"Failed to send notifications to Slack. Status Code: {response.status\_code}") except Exception as e:logger.error(f"Error while sending compliance alerts: {e}") def main():try:# Retrieve configuration values from Parameter Storepatch\_group = get\_parameter(PATCH\_GROUP\_PARAMETER\_NAME)slack\_webhook\_url = get\_parameter(SLACK\_WEBHOOK\_URL\_PARAMETER\_NAME)error\_slack\_webhook\_url = get\_parameter(ERROR\_SLACK\_WEBHOOK\_URL\_PARAMETER\_NAME) # Scan for compliance and send alertsnon\_compliant\_instances, patch\_info = scan\_compliance(patch\_group)notify\_compliance\_changes(slack\_webhook\_url, error\_slack\_webhook\_url, non\_compliant\_instances, patch\_info) except Exception as e:logger.error(f"Error in main: {e}") if \_\_name\_\_ == "\_\_main\_\_":main() |
| --- | --- |

  Example Output  

| 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 | Timestamp: 2023-09-17 10:30:00 Non-Compliant Systems:i-34567890(Windows Server 2019)Missing Patches: 5 / Patch Severity: HighPatch1: CriticalPatch2: HighPatch3: CriticalPatch4: HighPatch5: Critical i-45678901(CentOS 7)Missing Patches: 3 / Patch Severity: HighPatch1: CriticalPatch2: HighPatch3: Medium |
| --- | --- |

###  Scheduled Execution  <br> Configure CloudWatch Events Rule:  
- Log in to the AWS Management Console.
- Navigate to CloudWatch.
- Click "Rules" in the left-hand menu.
- Click "Create Rule."
- In the "Event Source" section, choose "Event Source Type" as "Event Source Created by CloudWatch Events."
- In the "Targets" section, add your Lambda function created earlier.
- Define a schedule expression to specify how often the rule should trigger the Lambda function (e.g., daily, weekly).
- Click "Configure details" and provide a name and description for your rule.
- Click "Create Rule."

###  Triggering Notifications <br> Set up Notification Mechanisms:  
- Inside your Lambda function code, after identifying non-compliant instances based on your compliance rules, implement code to trigger notifications.
- Use AWS Simple Notification Service (SNS) to send notifications via email, SMS, or Slack webhooks.
- You can configure SNS topics to manage different types of notifications.

###  Automating Notification Delivery via Slack  <br> AWS Configuration Steps  <br>  Create an SNS Topic:  
- Log in to the AWS Management Console.
- Navigate to the Simple Notification Service (SNS).
- Click "Create Topic" and give it a name, such as "MySlackNotifications."

###  Define Subscriptions:  

- Within the SNS topic settings, click "Create Subscription."
- Choose the protocol "HTTPS."
- In the "Endpoint" field, provide the Slack webhook URL.
- Confirm the subscription by clicking "Create Subscription."

###  Access Policy Configuration:  
- In the SNS topic settings, go to the "Access Policy" section.
- Ensure that the policy allows publishing messages to the topic.
- Modify the policy if needed to grant the required permissions.

###  AWS Lambda Function (Optional):  
- If you're using Lambda to automate notifications, create a Lambda function that sends messages to the SNS topic.
- Configure the function to process events and publish messages to the SNS topic.

###  Slack Configuration Steps  <br> Create a Slack App:  
- Log in to your Slack workspace.
- Navigate to the Slack API website.
- Create a new Slack app for receiving notifications.

###  Configure Incoming Webhooks:  
- In the Slack app settings, navigate to "Incoming Webhooks."
- Activate incoming webhooks and create a new webhook.
- Customize the webhook's name, icon, and default channel.

###  Obtain Webhook URL:  
- Once the webhook is created, you'll receive a unique URL.
- This URL is used to send messages to your Slack channel.

###  Test the Integration:  
- Test the integration by sending a sample message to the webhook URL.
- Verify that the message appears in your Slack channel.

###  Integrate AWS SNS and Slack:  
- In the AWS SNS topic settings, ensure that the subscription endpoint is the Slack webhook URL.
- When SNS events occur, messages will be sent to Slack.

###  Monitor and Maintain:  
- Regularly monitor the integration to ensure notifications are delivered as expected.
- Adjust Slack channel settings or notification formatting if needed.

###  Automating Notification Delivery via Email  <br> AWS Configuration Steps <br> Create an SNS Topic:  
- Log in to the AWS Management Console.
- Navigate to the Simple Notification Service (SNS).
- Click "Create Topic" and give it a name, such as "MyEmailNotifications."

###  Define Subscriptions:  
- Within the SNS topic settings, click "Create Subscription."
- Choose the protocol "Email."
- Enter the email addresses to which you want to send notifications.
- Confirm the subscription by responding to the confirmation email sent to the specified email addresses.

###  Access Policy Configuration:  
- In the SNS topic settings, go to the "Access Policy" section.
- Ensure that the policy allows publishing messages to the topic.
- Modify the policy if needed to grant the required permissions.

###  AWS Lambda Function (Optional):  
- If you're using Lambda to automate notifications, create a Lambda function that sends messages to the SNS topic.
- Configure the function to process events and publish messages to the SNS topic.

###  Email Configuration Steps  <br> Check Email Service Support:  
- Ensure that the email addresses you provided are valid and have access to the email service you intend to use.

###  Access Your Email Service:  
- Log in to your email service (e.g., Gmail, Outlook, or another email provider).
- Consider creating a filter or label for AWS notifications to keep them organized in your inbox.
Whitelist AWS SNS Email Address (if needed) to keep them out of your spam or junk folder. Consider whitelisting SNS email address.

###  Test the Integration:  
- Trigger an SNS event or Lambda function that publishes a test message to the SNS topic.
- Verify that the email notifications are sent to the specified email addresses.

###  Monitor and Maintain:  
- Regularly monitor your email inbox for notifications.
- Adjust email filters, labels, or settings if needed to manage notifications effectively.

###  AWS Config for Enhanced Monitoring and Compliance Tracking <br> Enable AWS Config:
- Access AWS Config in the AWS Management Console.
- Choose the AWS regions to monitor.
- Enable AWS Config, which will begin recording configuration changes.

###  Create Configuration Rules:  
- Define custom or use predefined configuration rules that are tailored to Windows patching compliance. For example, ensure instances are running with specific patch levels.

###  Notification Configuration:  
- Set up SNS topics for notifications within AWS Config.
- Configure rules to send notifications when compliance changes are detected.