## SSM Patching (Windows)

### Automating Patch Management and Compliance Checks in AWS
Automating the installation of patches and ensuring compliance across your AWS instances is crucial for maintaining security and system stability. This guide provides a detailed step-by-step process for automating patch management and compliance checks inside AWS using AWS Systems Manager, AWS Lambda, and other AWS services.

### Prerequisites
Before you begin, ensure you have the following prerequisites in place:

1. **AWS Account:** You should have an active AWS account with the necessary permissions to create and configure AWS resources.
2. **AWS CLI:** Install and configure the AWS Command Line Interface (CLI) to interact with AWS services.

### Step 1: Create an IAM Role
Create an IAM role with the appropriate permissions for AWS Lambda to interact with AWS Systems Manager:

1. Log in to the AWS Management Console.
2. Navigate to the IAM service.
3. Click "Roles" in the left navigation pane.
4. Click "Create role."
5. Choose "AWS service" as the type of trusted entity.
6. In the "Use case" section, select "Lambda."
7. Attach policies such as AWSLambda_FullAccess and AmazonSSMReadOnlyAccess to this role.
8. Complete the role creation process.

### Step 2: Automating installation and updating of the SSM Agent using State Manager; Create a custom association document

1. Open the AWS Management Console.
2. Navigate to AWS Systems Manager.
3. In the left navigation pane, choose "State Manager."
4. Click "Create association" to create a new association.
5. In the "Create Association" wizard, choose "Custom association."
6. Configure the association details, including the targets (instances) and the schedule for updates.
7. In the "Association document details" section, create a JSON document specifying the steps required for SSM Agent installation and update.
8. Review and create the association.

### Step 3: Updating Patch Baselines
In the AWS Management Console, navigate to AWS Systems Manager.

1. In the left navigation pane, choose "Patch Manager."
2. Click "Patch baselines" to view available baselines.
3. You can customize an existing baseline or create a new one.
4. In the baseline configuration, select "Edit patch groups" and add relevant instances to the patch group.
5. Scroll down to the "Approval rules" section.
6. Click "Create approval rule" to set up a rule for automatically approving patches.
7. In the approval rule configuration, you can specify criteria for approval, including classification, severity, etc.
8. Save the approval rule.

### Step 4: Create an SNS Topic for Notifications

To receive notifications about compliance changes, create an SNS topic. Here's how:

1. Log in to the AWS Management Console.
2. Navigate to the Simple Notification Service (SNS).
3. Click "Create topic" and give it a name, e.g., "MyComplianceNotifications."
4. Define subscriptions, such as via Slack, email addresses, etc., for receiving notifications.
5. Configure access policies to allow publishing messages to the topic.
6. Go back to your Patch Baseline in Systems Manager.
7. In the baseline's configuration, under "Approval rules," set up notifications to the SNS topic you created.

### Step 5: SSM Run Command and kicking off patching
In AWS Systems Manager, navigate to "Run Command."

1. Click "Run a command."
2. In the "Command document" list, choose "AWS-RunPatchBaseline" for patching.
3. Select the instances or patch groups you want to target.
4. Configure any additional parameters, if necessary.
5. Run the command.

### Step 6: Monitoring patches and notifications
In the AWS Management Console, navigate to AWS Systems Manager.

1. Go to "Patch Manager" and select "Patch compliance."
2. Here, you can see the compliance status of your instances.
3. To set up notifications, go to the SNS topic you created earlier for patch notifications.
4. Add subscriptions for your team, like Slack webhooks or email addresses.
5. Whenever there's a compliance change, SSM will send notifications to the subscribed endpoints.

### Step 7: SSM Association Compliance
In AWS Systems Manager, navigate to "Compliance" under "Patch Manager."

1. You can view the compliance status of your instances here.
2. For detailed reports, go to "Create an association compliance report."
3. Configure the report details, including the association ID and compliance type.
4. Generate the report.

### Step 8: Automating instance reboots
In the AWS Management Console, navigate to AWS Systems Manager.

1. Go to "Run Command."
2. Choose "Run a command."
3. Select the instances that need a reboot.
4. Choose "AWS-RunPowerShellScript" as the command document.
5. In the command parameters, use PowerShell to schedule a reboot. For example: Restart-Computer -Force -Wait
6. Run the command.

### Step 9: SSM Automation for rollback in case a patch goes awry
In AWS Systems Manager, go to "Automation."

1. Click "Execute automation."
2. Select the desired automation document, like "AWS-RollbackPatch."
3. Specify the targets (instances) affected by the problematic patch.
4. Configure any additional parameters required for the rollback.
5. Run the automation.

### Step 10: Create maintenance windows for scheduled patching to minimize disruption
In AWS Systems Manager, go to "Maintenance Windows."

1. Click "Create maintenance window."
2. Configure the maintenance window settings, including the schedule, duration, and targets (instances).
3. Add tasks to the maintenance window, specifying which patches to install and when.
4. Save and activate the maintenance window.

### Step 11: Patch approval process: Set up rules to ensure patches are tested before production deployment
In AWS Systems Manager, go to "Patch Manager."

1. Configure patch baselines as we discussed earlier.
2. In the "Approval rules" section, set up a manual approval rule.
3. Specify the approval process, such as involving a designated team member or using SNS for notification.
4. Approve patches once they've been tested and are ready for production.

### Step 12: Address reporting and compliance auditing
In AWS Systems Manager, navigate to "Compliance" under "Patch Manager."

1. Use predefined or custom filters to generate compliance reports.
2. Schedule reports to run at regular intervals.
3. Configure SNS notifications to alert you when compliance status changes.
4. Use AWS CloudWatch Events to trigger additional actions based on compliance changes.

### Step 13: Automating Patch Scheduling

**AWS Lambda Function Setup:**

1. Log in to the AWS Management Console.
2. Navigate to Lambda and create a new function.
3. Choose "Author from scratch" and configure the basic settings.
4. In the function code, use the AWS SDK to interact with Systems Manager Patch Manager. You can use the boto3 library for Python scripts.
5. Define the necessary IAM role with permissions for Systems Manager.

### Step 14: Configure CloudWatch Events Rule
- CloudWatch Events will trigger the Lambda function based on your desired schedule:
1. Log in to the AWS Management Console.
2. Navigate to CloudWatch.
3. Click "Rules" in the left-hand menu.
4. Click "Create Rule."
5. In the "Event Source" section, choose "Event Source Type" as "Event Source Created by CloudWatch Events."
6. Add your Lambda function as the target.
7. Define a schedule expression (e.g., cron or rate expression) for when the rule should trigger the Lambda function (e.g., daily or weekly).
8. Provide a name and description for your rule.
9. Create the rule.

### Step 15: Define Patch Baseline and Target Instances
 - Define your patch baseline in AWS Systems Manager Patch Manager, specifying the patches to apply.
 - Ensure your instances are tagged appropriately or organized into Systems Manager groups based on criteria like environment or application.

### Step 16: Scheduling Patching Tasks
 - In your Lambda function code, use the AWS SDK to create patching tasks.
 - Ensure that maintenance windows and prerequisites are met based on your defined schedule.

### Step 17: Automating Compliance Checks
- Lambda Function Development:
1. Create a new Lambda function or use an existing one.
2. In the function code, utilize the AWS SDK to scan Systems Manager compliance data.

### Step 18: Scheduled Execution
 - Configure the CloudWatch Events rule, similar to patch scheduling, to trigger the Lambda function periodically.

### Step 19: Check for Compliance
 - In your Lambda code, use the AWS SDK to check for compliance across instances.
 - Implement logic to identify non-compliant instances based on your compliance rules.

### Step 20: Automating Compliance Checks
- Set up AWS Lambda Function for Patch Scheduling:
1. Log in to the AWS Management Console.
2. Navigate to the Lambda service.
3. Create a new Lambda function using the "Author from scratch" option.
4. Configure the function with:
   - A unique Function Name: (e.g., "ComplianceChecker")
   - Runtime: (e.g., Python 3.8)
   - Execution Role: IAM Role created in Step 1 (e.g., AWSLambda_FullAccess and AmazonSSMReadOnlyAccess)
5. Use the provided code as a template to interact with AWS Systems Manager Patch Manager.

### Step 21: Function Code
 - Write Code to Scan Systems Manager Compliance Data:
   - Inside your Lambda function code, use the Boto3 library to interact with AWS services.

### Step 22: Scheduled Execution
- Configure CloudWatch Events Rule:
1. Log in to the AWS Management Console.
2. Navigate to CloudWatch.
3. Click "Rules" in the left-hand menu.
4. Click "Create Rule."
5. In the "Event Source" section, choose "Event Source Type" as "Event Source Created by CloudWatch Events."
6. In the "Targets" section, add your Lambda function created earlier.
7. Define a schedule expression to specify how often the rule should trigger the Lambda function (e.g., daily, weekly).
8. Click "Configure details" and provide a name and description for your rule.
9. Click "Create Rule."

### Step 23: Triggering Notifications
- Set up Notification Mechanisms:
1. Inside your Lambda function code, after identifying non-compliant instances based on your compliance rules, implement code to trigger notifications.
2. Use AWS Simple Notification Service (SNS) to send notifications via email, SMS, or Slack webhooks.
3. You can configure SNS topics to manage different types of notifications.

### Step 24: Automating Notification Delivery via Slack
- AWS Configuration Steps
1.  Create an SNS Topic:
    - Log in to the AWS Management Console.
    - Navigate to the Simple Notification Service (SNS).
    - Click "Create Topic" and give it a name, such as "MySlackNotifications."
2. Define Subscriptions:
    - Within the SNS topic settings, click "Create Subscription."
    - Choose the protocol "HTTPS."
    - In the "Endpoint" field, provide the Slack webhook URL.
    - Confirm the subscription by clicking "Create Subscription."
3. Access Policy Configuration:
    - In the SNS topic settings, go to the "Access Policy" section.
    - Configure an access policy that allows SNS to publish messages to the topic.

### Step 25: Sending Notifications
- Inside your Lambda function code, use the Boto3 library to interact with SNS and send notifications to the configured SNS topic.
- Here's an example of sending a Slack message using a webhook:

```python
import requests

def send_slack_notification(message, webhook_url):
    try:
        # Compose the payload for the Slack message
        payload = {
            "text": message,
        }

        # Send the message to the Slack webhook URL
        response = requests.post(webhook_url, json=payload)

        # Check the response for success
        if response.status_code == 200:
            logger.info("Slack notification sent successfully.")
        else:
            logger.error(f"Failed to send Slack notification. Status code: {response.status_code}")
    except Exception as e:
        logger.error(f"Error sending Slack notification: {e}")

### Step 26: Testing and Deployment
Test your Lambda function to ensure it successfully scans compliance data and triggers notifications.
Deploy the Lambda function and CloudWatch Events rule to automate compliance checks and notifications.

### Conclusion
Automating patch management and compliance checks in AWS using AWS Systems Manager, AWS Lambda, and CloudWatch Events streamlines the process, enhances security, and ensures the health of your cloud infrastructure. By following these steps, you can establish a robust and automated system for managing patches and staying compliant with security standards.

Please note that this guide provides a high-level overview, and specific implementation details may vary based on your organization's requirements and infrastructure. Always follow AWS best practices and security guidelines when implementing such automation in a production environment.