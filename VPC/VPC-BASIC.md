# VPC Basic Lab

<p align="center">
  <img src="https://img.shields.io/badge/AWS-VPC-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Lab-Basic-2496ED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Hands--on-2EA44F?style=for-the-badge" />
</p>

<p align="center">
  <b>Build a VPC with public and private subnets, connect to a private EC2 through a Bastion Host, and access S3 through a VPC Gateway Endpoint.</b>
</p>

---

## 1. Lab Overview

### Architecture components

- 1 VPC
- 2 Public Subnets
- 2 Private Subnets
- Internet Gateway
- NAT Gateway
- S3 Gateway VPC Endpoint
- Public Route Table
- Private Route Table
- Bastion Host
- Private Web Server

### Objectives

After completing this lab, you will be able to:

- Create a VPC with public and private subnets across two Availability Zones.
- Deploy a Bastion Host in a public subnet.
- Deploy an EC2 instance in a private subnet.
- SSH from your local machine to the Bastion Host, then to the private EC2 instance.
- Verify outbound internet access from the private instance.
- Access S3 through an S3 Gateway VPC Endpoint.

### Architecture

<img width="827" height="501" alt="image" src="https://github.com/user-attachments/assets/7967b085-f2d9-45d6-bb50-4948b3639a90" />

The workflow is:

1. Connect from your local machine to the Bastion Host.
2. Connect from the Bastion Host to the private EC2 instance.
3. From the private instance, test internet connectivity and S3 access.

---

## 2. Create the VPC

In the AWS Management Console, open **VPC → Create VPC**.

Configure the VPC as follows:

| Setting | Value |
|---|---|
| Resources to create | VPC and more |
| Auto-generate | Enabled |
| Name | `d-vpc-saa-001` |
| IPv4 CIDR block | `10.0.0.0/16` |
| Number of Availability Zones | `2` |
| Number of public subnets | `2` |
| Number of private subnets | `2` |
| NAT gateways | `In 1 AZ` |
| VPC endpoints | `S3 Gateway` |
| Other settings | Leave as default |

<img width="819" height="403" alt="image" src="https://github.com/user-attachments/assets/24b0fa89-9779-4e3b-8378-ad36015fb182" />
<img width="657" height="667" alt="image" src="https://github.com/user-attachments/assets/2b49dd77-86f5-4afb-824c-ca0e970abe90" />

---

## 3. Create the Bastion Host

The Bastion Host is an EC2 instance deployed in a **public subnet**. It acts as an intermediary that allows SSH access to EC2 instances in private subnets.

- Place the Bastion Host in a public subnet.
- Allow SSH access from your local machine.
- Use it as the intermediate host to connect to private EC2 instances.

### 3.1. Create a Security Group for the Bastion Host

| Setting | Value |
|---|---|
| Name | `d-sg-SAA-vpc-basion-host` |
| Description | `Allow ssh from internet` |
| VPC | `d-vpc-saa-001-vpc` |

**Inbound rules**

| Type | Protocol | Port range | Source |
|---|---|---:|---|
| SSH | TCP | 22 | `0.0.0.0/0` |

**Outbound rules**

| Type | Protocol | Port range | Destination |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

**Tag**

| Key | Value |
|---|---|
| Name | `d-sg-SAA-vpc-basion-host` |

<img width="822" height="373" alt="image" src="https://github.com/user-attachments/assets/a5f876d4-d98d-4143-95cc-58e2d0c80ee8" />

### 3.2. Create the Bastion Host EC2 Instance

| Setting | Value |
|---|---|
| Name | `d-ec2-SAA-vpc-bastion-host` |
| OS | Amazon Linux 2023 (default) |
| Instance type | `t3.micro` (default) |
| Key pair | `d-key-SAA-common` (create one if it does not exist) |
| VPC | `d-vpc-saa-001-vpc` |
| Subnet | `d-vpc-saa-001-subnet-public1-us-east-1a` |
| Auto-assign public IP | Enable |
| Security Group | `d-sg-SAA-vpc-basion-host` |

<img width="823" height="680" alt="image" src="https://github.com/user-attachments/assets/4954de7c-9290-4787-8f31-1c022dfd89a3" />

---

## 4. Create the Private Web Server

The Web Server is an EC2 instance deployed in a **private subnet**. It does not receive a public IP address. Access it through the Bastion Host.

### 4.1. Create a Security Group for the Private Instance

| Setting | Value |
|---|---|
| Name | `d-sg-SAA-vpc-private-instance` |
| Description | `Allow ssh from bastion host` |
| VPC | `d-vpc-saa-001-vpc` |

**Inbound rules**

| Type | Protocol | Port range | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Select the Bastion Host security group |

**Outbound rules**

| Type | Protocol | Port range | Destination |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

**Tag**

| Key | Value |
|---|---|
| Name | `d-sg-SAA-vpc-private-instance` |

<img width="801" height="481" alt="image" src="https://github.com/user-attachments/assets/d6216695-66ac-437f-83eb-b874f419ef5f" />

### 4.2. Create the Private EC2 Instance

| Setting | Value |
|---|---|
| Name | `d-ec2-SAA-vpc-private-instance` |
| OS | Amazon Linux 2023 (default) |
| Instance type | `t3.micro` (default) |
| Key pair | `d-key-SAA-common` |
| VPC | `d-vpc-saa-001-vpc` |
| Subnet | `d-vpc-saa-001-subnet-private1-us-east-1a` |
| Auto-assign public IP | Disable |
| Security Group | `d-sg-SAA-vpc-private-instance` |

<img width="818" height="736" alt="image" src="https://github.com/user-attachments/assets/bfa5bc2b-fbec-49c3-9e09-b7329200cfb3" />

---

## 5. Connect to the Private EC2 Instance Through the Bastion Host

### 5.1. SSH to the Bastion Host

From your local machine, connect to the Bastion Host using its public IP address and the downloaded key pair.

<img width="778" height="357" alt="image" src="https://github.com/user-attachments/assets/e0a00964-d8ce-4615-a7a3-00c986ec7d46" />

### 5.2. Copy the Key Pair to the Bastion Host

On the Bastion Host, create a PEM file:

```bash
nano d-key-SAA-common.pem
```

Copy the contents of the downloaded `d-key-SAA-common.pem` file into the editor.

Save and exit:

- Press `Ctrl + X`.
- Press `Y` to confirm.
- Press `Enter` to save.

Set the correct file permission:

```bash
chmod 0400 d-key-SAA-common.pem
```

### 5.3. SSH to the Private EC2 Instance

From the Bastion Host, run the following command. Replace the placeholder with the private IP address of the Web Server:

```bash
ssh -i "d-key-SAA-common.pem" ec2-user@<PRIVATE_EC2_PRIVATE_IP>
```

<img width="773" height="587" alt="image" src="https://github.com/user-attachments/assets/f77fc6e8-ed42-423b-adcc-ae964660395b" />

---

## 6. Test Internet Connectivity

From the private EC2 instance, run:

```bash
curl google.com
```

This tests outbound internet connectivity from the private subnet.

<img width="816" height="153" alt="image" src="https://github.com/user-attachments/assets/a1981e8d-c9e8-4b18-a49d-fe2c3566544f" />

---

## 7. Configure S3 Access Through the VPC Endpoint

Attach the IAM role below to the private EC2 instance:

```text
SAAEC2S3FullAccessRole
```

<img width="783" height="448" alt="image" src="https://github.com/user-attachments/assets/a1b4c4b3-4011-4696-8f11-b49572640779" />

<img width="833" height="312" alt="image" src="https://github.com/user-attachments/assets/e649bfd1-7271-4b96-b7f5-01d0f88f6a5a" />

<img width="828" height="380" alt="image" src="https://github.com/user-attachments/assets/9a5249c2-9103-4def-a96c-7b6d1e03e3f8" />

### Test S3 access

Connect to the private EC2 instance and run:

```bash
aws s3 ls
```

This command lists the S3 buckets accessible to the instance.

If the AWS account does not contain any buckets, the command may return an empty result. If it completes without an access or connectivity error, the test is successful.

<img width="681" height="125" alt="image" src="https://github.com/user-attachments/assets/b8f40874-7431-4057-87da-fae5d29a9dd8" />

---

## 8. Cleanup

To avoid unnecessary AWS charges, terminate the EC2 instances when they are no longer needed.

- Terminate the Bastion Host EC2 instance.
- Terminate the Private EC2 instance.
- Remove other lab resources if they are no longer needed, including the NAT Gateway and related VPC resources.

<img width="813" height="187" alt="image" src="https://github.com/user-attachments/assets/08737d5e-2bf0-45a0-a698-32d316066646" />

---

## 9. Lab Summary

In this lab, we created a VPC with public and private subnets, deployed a Bastion Host and a private EC2 instance, and tested connectivity from the private subnet.

We also configured an IAM role and tested S3 access through an S3 Gateway VPC Endpoint.

**Key concepts practiced:**

- VPC and subnet configuration
- Public and private routing
- Internet Gateway and NAT Gateway
- Bastion Host and SSH access
- Security Group rules
- IAM role for EC2
- S3 Gateway VPC Endpoint

---

<p align="center">
  <b>Build • Test • Troubleshoot • Repeat</b>
</p>
