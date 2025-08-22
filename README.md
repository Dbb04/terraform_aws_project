# Terraform AWS Project

### Creating AWS resources using Terraform

This project demonstrates how to use **Terraform** to provision  infrastructure on Amazon Web Services (**AWS**). The infrastructure is designed for high availability and scalability, utilizing an Application Load Balancer to distribute traffic across multiple EC2 instances in different Availability Zones. 
---

### Features & Components

This section outlines the key AWS resources and technologies used in the project.

* **Virtual Private Cloud (VPC):** A dedicated, isolated network environment for all resources.
* **Public Subnets:** Subnets created across multiple Availability Zones for high availability.
* **Internet Gateway:** Enables communication between the VPC and the public internet.
* **Route Tables:** Control network traffic flow within the VPC.
* **Security Groups:** Act as virtual firewalls to control inbound and outbound traffic to the EC2 instances and Load Balancer.
* **Application Load Balancer (ALB):** Distributes incoming web traffic across the web servers.
* **EC2 Instances:** The web servers running the application, automatically configured with a user data script.
* **S3 Bucket:** Created for optional use, such as storing logs or static content.

---

### Prerequisites

You will need the following software and accounts to run this project:

* An AWS account
* Terraform CLI installed
* AWS CLI installed and configured with your credentials

---

### How to Deploy

Follow these simple, step-by-step instructions to deploy the project:

1.  Clone this repository to your local machine.
2.  Navigate to the project directory in your terminal.
3.  Run `terraform init` to initialize the working directory and download the necessary provider plugins.
4.  Run `terraform plan` to see a preview of the resources Terraform will create.
5.  Run `terraform apply` to provision the infrastructure. Type `yes` when prompted to confirm the action.

---

### Cleanup

To destroy all the resources provisioned by Terraform and avoid incurring charges, run the following command:

```bash
terraform destroy


