# Cloud-Storage-creation-S3-and-Launching-an-EC2-Instance-in-AWS
Ex.2 Cloud storage creation (S3) and launching an (Ec2) instance in AWS
Aim:
To create a Simple Storage Service (S3) in AWS and to launch an EC2 instance in AWS. 
Procedure
a)	Steps to Create a first S3 Bucket:
Step 1: Sign in to the AWS Management Console
Go to https://console.aws.amazon.com/s3.
Step 2: Open the S3 Service
In the console, type S3 in the search bar and select S3 to open the service dashboard.
Step 3: Create Bucket
Click the Create bucket button.
Step 4: Configure Bucket Settings
•	Bucket name: Choose a globally unique name.
•	AWS Region: Select the region where you want to store your data.
Step 5: Object Ownership
Choose between:
	ACLs disabled (recommended) – Bucket owner has full control.
	ACLs enabled – Control access via access control lists.
Step 6: Block Public Access Settings
By default, all public access is blocked. Leave it as-is unless you need public access.
Step 7: Bucket Versioning (optional)
Choose whether to enable versioning for objects in the bucket.
Step 8: Encryption (optional)
Select encryption options (SSE-S3, SSE-KMS, or none).
Step 9: Advanced Settings (optional)
Add tags, configure logging, etc.
Step 10: Create the Bucket
Click Create bucket at the bottom of the page.
b)	i. Steps to launch an EC2 Instance
1.	Go to the EC2 Dashboard in AWS Console.
2.	Click on “Launch Instance”.
3.	Choose an Amazon Machine Image (AMI) (e.g., Amazon Linux).
4.	Select an instance type (e.g., t2.micro for Free Tier).

5.	Create or choose a key pair for SSH access.
6.	Configure network settings (use default VPC/subnet).
7.	Configure storage (default root volume is fine).
8.	Review the settings and click “Launch Instance”.
9.	Wait for the instance to enter the running state.

c)	Step 3: Connect to Your Instance
•	Linux: Use SSH command with your .pem key.
•	Windows: Use RDP with decrypted admin password.

d)	Steps to Clean Up (Terminate the Instance)
1.	Go to EC2 Instances.
2.	Select your instance → Instance State → Terminate.


Snap Shots:
Snap Shot 1: Simple Storage Service (S3)
Snap Shot 2:  EC2 (Elastic Compute Cloud) – Instance



<img width="1920" height="1200" alt="Screenshot (274)" src="https://github.com/user-attachments/assets/64ac6bc4-40cf-42f2-87f0-3e073a7605c4" />

<img width="1920" height="1200" alt="Screenshot (275)" src="https://github.com/user-attachments/assets/9b65614f-3008-4d37-87e2-147ddeef7dce" />

<img width="1920" height="1200" alt="Screenshot (276)" src="https://github.com/user-attachments/assets/c6129a1b-5b8e-48c6-9923-28630b9319f9" />

<img width="1920" height="1200" alt="Screenshot (277)" src="https://github.com/user-attachments/assets/6f888d65-b305-4f78-8b23-f5d34bda5060" />



<img width="1920" height="1200" alt="Screenshot (278)" src="https://github.com/user-attachments/assets/af9f1c0d-152d-41aa-9ac1-c47a18a8bacb" />




<img width="1920" height="1200" alt="Screenshot (279)" src="https://github.com/user-attachments/assets/1115f436-8633-401f-ab1c-d4796059a111" />


<img width="1920" height="1200" alt="Screenshot (280)" src="https://github.com/user-attachments/assets/4dc1286a-f64b-431d-992b-a4af37a56b4c" />




<img width="1920" height="1200" alt="Screenshot (281)" src="https://github.com/user-attachments/assets/8caf5d08-3f33-406c-be3e-a628a9166d78" />




<img width="1920" height="1200" alt="Screenshot (282)" src="https://github.com/user-attachments/assets/bb2835a4-7d85-4b5e-a68b-0e629a53796c" />


<img width="1920" height="1200" alt="Screenshot (283)" src="https://github.com/user-attachments/assets/6b4b8a7b-626c-45fb-8b72-c1bfd3d5f1fe" />


<img width="1920" height="1200" alt="Screenshot (284)" src="https://github.com/user-attachments/assets/dbbd9276-15ad-499f-a04a-fec06972b559" />


<img width="1920" height="1200" alt="Screenshot (285)" src="https://github.com/user-attachments/assets/c54e7c01-94aa-44fe-a7e1-a2181f058fa0" />


<img width="1920" height="1200" alt="Screenshot (286)" src="https://github.com/user-attachments/assets/69037d6f-0da7-4a7c-afe8-83dbaa5192cf" />






Result:
Thus, a Simple Storage Service (S3) and EC2 (Elastic Compute Cloud) - instance has been successfully created and launched in AWS
 
