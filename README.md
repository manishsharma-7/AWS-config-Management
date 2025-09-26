# AWS-config-Management
Example steps to maintain consistent standards for all launched resources using AWS Config

In this Practice lab, you will:
- Configure an AWS Config managed rule for S3 KMS encryption
- Configure an AWS Config mangaged rule for tagged resource

## Introduction
AWS Config is a fully managed service that provides you with an AWS resource inventory, configuration history, and configuration change notifications to enable security and governance.

1. In the top navigation bar search box, type: config and select AWS Config
<img width="887" height="334" alt="Screenshot 2025-09-26 at 2 13 17 pm" src="https://github.com/user-attachments/assets/798ed1a4-c62a-42a5-9887-6e899189d08d" />

2. On the AWS Config console home page, click Get started
<img width="820" height="326" alt="Screenshot 2025-09-26 at 2 16 02 pm" src="https://github.com/user-attachments/assets/8fc7f026-35ad-4f27-9c79-920427756374" />

3.  In the Settings step, for Recording strategy, choose Specific resource types.
    For Resource type, on the dropdown list, choose AWS EC2 Instance.
    For Frequency, choose Continuous.
    Click Add resource type.
    Go to the next step.
    <img width="864" height="597" alt="Screenshot 2025-09-26 at 2 17 57 pm" src="https://github.com/user-attachments/assets/2f521615-44c3-4010-9ec3-ac2f2ec7dfcd" />

4.   For Resource type, choose AWS S3 Bucket.
     For Frequency, choose Continuous.
     For IAM role for AWS Config, choose Choose a role from your account.
     Under Existing roles, choose AWSServiceRoleForConfig.
     Go to the next step.
     <img width="896" height="562" alt="Screenshot 2025-09-26 at 2 18 59 pm" src="https://github.com/user-attachments/assets/61e72c19-2d85-452b-b563-01efea28510f" />


5. The Delivery method defines which Amazon Simple Storage Service (Amazon S3) bucket AWS Config sends configuration history and configuration snapshot files to.
    For Amazon S3 bucket, choose the radio button to select Choose a bucket from your account.
    For S3 bucket name, choose config-bucket.
    For Prefix, type:
    <img width="777" height="501" alt="Screenshot 2025-09-26 at 2 20 38 pm" src="https://github.com/user-attachments/assets/fa3addf9-e3ea-4cd3-a313-6240df33a367" />


6. An AWS Config rule represents desired configurations for a resource and is evaluated against configuration changes on the relevant resources, as recorded by AWS Config.
   In the Rules step, in the AWS Managed Rules search box, type: 
      s3-default-encryption-kms
   Choose Name = s3-default-encryption-kms from the dropdown menu.
   Under Name, choose s3-default-encryption-kms.
   Click Next.
   <img width="739" height="517" alt="Screenshot 2025-09-26 at 2 23 00 pm" src="https://github.com/user-attachments/assets/89490342-1838-4763-9e37-6e1fb023adac" />
   <img width="768" height="421" alt="Screenshot 2025-09-26 at 2 23 48 pm" src="https://github.com/user-attachments/assets/0bef6925-7b79-4d05-8cce-f3885b2a1c89" />

Note: You can use the AWS Config console, AWS Command Line Interface (AWS CLI), and AWS Config API to look up the resources that AWS Config has taken an inventory of, or discovered, including deleted resources and resources that AWS Config is not currently recording.   



-- AWS Config provides predefined AWS managed rules and customizable rules that AWS Config uses to evaluate whether your AWS resources comply with common best practices.

7. Add new Rule, Tag (A tag is a label that you assign to an AWS resource. Each tag consists of a key and an optional value, both of which you define.)
    <img width="721" height="377" alt="Screenshot 2025-09-26 at 2 28 47 pm" src="https://github.com/user-attachments/assets/e6272420-bb33-4fd9-9bce-97d947ccc75a" />

8. In the Specify rule type step, for Select rule type, choose Add AWS managed rule.
    In the AWS Managed Rules section, in the search box, type: 
        required-tags
    Choose required-tags.
    Scroll down to the list of AWS Managed rules..
    Go to the next step.
    In the Configure rule step, review the Details section.
    Scroll down to Evaluation mode.
    For Scope of changes, choose Resources.
    For Resource category, choose AWS resources.
    For Resource type, choose AWS EC2 Instance.
    Scroll down to Parameters.
   

    <img width="742" height="451" alt="Screenshot 2025-09-26 at 2 30 27 pm" src="https://github.com/user-attachments/assets/c6ecc6a9-2cd0-4b63-bed7-dc44a31d705a" />
    
    <img width="774" height="578" alt="Screenshot 2025-09-26 at 2 31 04 pm" src="https://github.com/user-attachments/assets/82cf28b6-62c5-43f6-a64e-71d1d71006ac" />

    <img width="832" height="544" alt="Screenshot 2025-09-26 at 2 31 55 pm" src="https://github.com/user-attachments/assets/9baa1eda-869f-4bc4-a296-bb7d1b589af8" />

    <img width="749" height="594" alt="Screenshot 2025-09-26 at 2 32 18 pm" src="https://github.com/user-attachments/assets/acf3f035-41c6-4cef-a246-311b012511ab" />

    
10. In the Parameter section, enter the value.
    In the Rule tags - optional, click on remove and press next.

    <img width="705" height="578" alt="Screenshot 2025-09-26 at 2 34 35 pm" src="https://github.com/user-attachments/assets/71948b3c-3ba7-44d5-9be6-17d8a9f01d68" />
    
    <img width="846" height="584" alt="Screenshot 2025-09-26 at 2 36 16 pm" src="https://github.com/user-attachments/assets/36454fc6-99cb-4547-ac07-5e375ab44afb" />


