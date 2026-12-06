# ☁️ AWS VPC Peering Lab

<p align="center">
  <img src="https://img.shields.io/badge/AWS-VPC%20Peering-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Networking-VPC-2496ED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Basic-2EA44F?style=for-the-badge" />
</p>

<p align="center">
  <b>Connecting two isolated AWS VPCs using VPC Peering.</b>
</p>

---

## 📌 1. Lab Overview

### Architecture Components

The architecture consists of the following components:

**VPC A**
- Internet Gateway
- 1 Public Subnet
- Public Route Table

**VPC B**
- Internet Gateway
- 1 Public Subnet
- Public Route Table

**Compute**
- 2 EC2 Instances deployed in separate VPCs.

After completing the infrastructure setup, we will test connectivity from Server A to Server B through VPC Peering.

---

## 🏗️ 2. Lab Implementation

### Step 1: Create VPC A

Navigate to **VPC Console → Create VPC**.

Configure the following settings:

| Setting | Value |
|:---|:---|
| Resources to create | VPC and more |
| Auto-generate | Check |
| Name | `d-vpc-saa-01` |
| IPv4 CIDR block | `10.1.0.0/16` |
| Number of Availability Zones (AZs) | 1 |
| Number of public subnets | 1 |
| Number of private subnets | 0 |
| NAT gateways | None |
| VPC endpoints | None |
| Remaining settings | Default |

**VPC A Configuration**

<img width="366" height="760" alt="image" src="https://github.com/user-attachments/assets/c046f67d-0db9-43bc-972e-9257167bbecb" />

<img width="632" height="616" alt="image" src="https://github.com/user-attachments/assets/c2d41a9b-4f64-45fa-9ee6-8a007fd496f7" />

---

### Step 2: Create VPC B

Navigate to **VPC Console → Create VPC**.

Configure the following settings:

| Setting | Value |
|:---|:---|
| Resources to create | VPC and more |
| Auto-generate | Check |
| Name | `d-vpc-saa-02` |
| IPv4 CIDR block | `10.2.0.0/16` |
| Number of Availability Zones (AZs) | 1 |
| Number of public subnets | 1 |
| Number of private subnets | 0 |
| NAT gateways | None |
| VPC endpoints | None |
| Remaining settings | Default |

**VPC B Configuration**

<img width="319" height="282" alt="image" src="https://github.com/user-attachments/assets/54e60fad-f516-4a1e-b6cc-879747aae343" />

---

### Step 3: Create VPC Peering Connection

To establish connectivity between the two VPCs, we need to create a VPC Peering Connection.

Navigate to:

**VPC Console → Peering Connections → Create Peering Connection**

<img width="720" height="459" alt="image" src="https://github.com/user-attachments/assets/821139b5-8d25-48c9-b32f-d3aa00266712" />

Configure the following settings:

| Setting | Value |
|:---|:---|
| Name | `d-peering-saa-vpc01-and-vpc02` |
| Requester | `d-vpc-saa-01-vpc` |
| Accepter | `d-vpc-saa-02-vpc` |

Click **Create peering connection**.

<img width="896" height="723" alt="image" src="https://github.com/user-attachments/assets/2de94556-ecfe-4238-8dce-a284fcc3bcfb" />

The VPC Peering Connection has been created, but its status is **Pending Acceptance**.

The accepter VPC must accept the peering request before the connection becomes active.

<img width="732" height="581" alt="image" src="https://github.com/user-attachments/assets/50e752e5-8ab6-417c-8cdb-1e35500eb22f" />

After accepting the request, the VPC Peering Connection is successfully established.

<img width="515" height="130" alt="image" src="https://github.com/user-attachments/assets/82bc3760-7f62-4faf-bceb-3e1dc3ee72ff" />

---

### Step 4: Update Route Tables

After establishing the VPC Peering Connection, we need to update the route tables of both VPCs to allow traffic to flow through the peering connection.

#### 4.1. Update Route Table for VPC A

Navigate to:

**VPC Console → Route Tables → Select VPC A Route Table → Edit Routes**

<img width="881" height="872" alt="image" src="https://github.com/user-attachments/assets/67fa1299-3388-4ddb-8b8a-d9a3c5f83c4b" />

Route Table Name: `d-vpc-saa-01-rtb-public`

Configure the following routes:

| Destination | Target | Note |
|:---|:---|:---|
| `0.0.0.0/0` | `igw-xxxxxxxx` | Default route, do not modify |
| `10.1.0.0/16` | `local` | Default route, do not modify |
| `10.2.0.0/16` | `pcx-xxxxxxxx` | Select the created VPC Peering Connection |

<img width="910" height="640" alt="image" src="https://github.com/user-attachments/assets/5b1add89-3c00-4972-bece-f86cd8efc062" />

Click **Save changes** to apply the configuration.

#### 4.2. Update Route Table for VPC B

Perform the same configuration for VPC B.

Navigate to:

**VPC Console → Route Tables → Select VPC B Route Table → Edit Routes**

<img width="897" height="514" alt="image" src="https://github.com/user-attachments/assets/4c2fada0-d2de-43db-96df-12b7ac64016f" />

Route Table Name: `d-vpc-saa-02-rtb-public`

Configure the following routes:

| Destination | Target | Note |
|:---|:---|:---|
| `0.0.0.0/0` | `igw-xxxxxxxx` | Default route, do not modify |
| `10.2.0.0/16` | `local` | Default route, do not modify |
| `10.1.0.0/16` | `pcx-xxxxxxxx` | Select the created VPC Peering Connection |

<img width="892" height="626" alt="image" src="https://github.com/user-attachments/assets/a95a7468-ec6c-4cf6-a2e9-cfdb1d93b07b" />

Click **Save changes** to apply the configuration.

---

### Step 5: Create Security Groups

We need to create a Security Group for each EC2 instance to allow communication between the two VPCs.

#### 5.1. Create Security Group for VPC A

Create a Security Group for the EC2 instance in VPC: `d-vpc-saa-01-vpc`.

**Basic Configuration**

| Setting | Value |
|:---|:---|
| Name | `d-sg-saa-01` |
| Description | `Allow all connection` |
| VPC | `d-vpc-saa-01-vpc` |

**Inbound Rules**

| Type | Protocol | Port Range | Source |
|:---|:---|:---|:---|
| All ICMP v4 | All | All | `10.2.0.0/16` |
| SSH | TCP | 22 | `0.0.0.0/0` |

**Outbound Rules**

| Type | Protocol | Port Range | Destination |
|:---|:---|:---|:---|
| All traffic | All | All | `0.0.0.0/0` |

**Tags**

| Key | Value |
|:---|:---|
| Name | `d-sg-saa-01` |

<img width="901" height="882" alt="image" src="https://github.com/user-attachments/assets/89b4ae42-6915-4013-9031-427ceb088c80" />

#### 5.2. Create Security Group for VPC B

Create a Security Group for the EC2 instance in VPC: `d-vpc-saa-02-vpc`.

**Basic Configuration**

| Setting | Value |
|:---|:---|
| Name | `d-sg-saa-02` |
| Description | `Allow all connection` |
| VPC | `d-vpc-saa-02-vpc` |

**Inbound Rules**

| Type | Protocol | Port Range | Source |
|:---|:---|:---|:---|
| All ICMP v4 | All | All | `10.1.0.0/16` |
| SSH | TCP | 22 | `0.0.0.0/0` |

**Outbound Rules**

| Type | Protocol | Port Range | Destination |
|:---|:---|:---|:---|
| All traffic | All | All | `0.0.0.0/0` |

**Tags**

| Key | Value |
|:---|:---|
| Name | `d-sg-saa-02` |

<img width="898" height="873" alt="image" src="https://github.com/user-attachments/assets/c7710da9-168c-42e4-bc82-d191c4c4a680" />

---

### Step 6: Create EC2 Instances

We will deploy one EC2 instance in each VPC.

#### 6.1. Create EC2 Instance in VPC A

Navigate to **EC2 Console → Instances → Launch Instance**.

Configure the following settings:

| Setting | Value |
|:---|:---|
| Name | `d-ec2-saa-01` |
| OS | Default (Amazon Linux 2023) |
| Instance type | Default (`t3.micro`) |
| Key pair | `d-key-SAA-common` |
| VPC | `d-vpc-saa-01-vpc` |
| Subnet | `d-vpc-saa-01-subnet-public1-us-east-1a` |
| Auto-assign public IP | Enable |
| Security Group | `d-sg-saa-01` |

If the key pair does not exist, create a new one.

<img width="882" height="681" alt="image" src="https://github.com/user-attachments/assets/2c499cbe-9b54-4484-bd7c-c6cbf5b1015d" />

#### 6.2. Create EC2 Instance in VPC B

Navigate to **EC2 Console → Instances → Launch Instance**.

Configure the following settings:

| Setting | Value |
|:---|:---|
| Name | `d-ec2-saa-02` |
| OS | Default (Amazon Linux 2023) |
| Instance type | Default (`t3.micro`) |
| Key pair | `d-key-SAA-common` |
| VPC | `d-vpc-saa-02-vpc` |
| Subnet | `d-vpc-saa-02-subnet-public1-us-east-1a` |
| Auto-assign public IP | Enable |
| Security Group | `d-sg-saa-02` |

If the key pair does not exist, create a new one.

<img width="885" height="620" alt="image" src="https://github.com/user-attachments/assets/891800de-e1d6-4756-8ef4-a153a288ec24" />

<img width="893" height="165" alt="image" src="https://github.com/user-attachments/assets/a6dc5954-969b-4119-bac6-5065c6d60510" />

---

## 🧪 3. Connectivity Testing

To verify that VPC Peering is working correctly, we will test connectivity between the two EC2 instances in separate VPCs.

### Step 1: Connect to EC2 Instance in VPC A

Connect to the EC2 instance in VPC A using **EC2 Instance Connect**.

<img width="455" height="225" alt="image" src="https://github.com/user-attachments/assets/d3daa407-9850-4249-b793-37b266d7ecce" />

### Step 2: Get the Private IP Address of EC2 Instance B

Retrieve the Private IP address of the EC2 instance in VPC B.

<img width="901" height="837" alt="image" src="https://github.com/user-attachments/assets/98f706d7-9252-4036-b29a-551ae6d008b0" />

### Step 3: Ping EC2 Instance in VPC B

From the EC2 instance in VPC A, execute the following command:

```bash
ping <private-ip-of-ec2-instance-in-vpc-b>
```

Replace the placeholder with the actual private IP address of EC2 instance B.

<img width="425" height="343" alt="image" src="https://github.com/user-attachments/assets/aa9215a0-bc85-4424-901a-19154b3ebdcc" />

<details>
<summary><b>✅ Test Result: Ping Successful!</b></summary>

The ping test was successful, confirming that both EC2 instances can communicate with each other using their private IP addresses through the VPC Peering Connection.

</details>

---

## 🧹 4. Cleanup

Delete the resources in the following order to avoid unnecessary AWS charges.

### Step 1: Terminate EC2 Instances

Terminate the following EC2 instances:

- `d-ec2-saa-01`
- `d-ec2-saa-02`

<img width="878" height="355" alt="image" src="https://github.com/user-attachments/assets/e7f0a255-f8b5-4301-8451-5be1ab868300" />

### Step 2: Delete VPC Peering Connection

Delete the VPC Peering Connection created during this lab.

<img width="818" height="461" alt="image" src="https://github.com/user-attachments/assets/bf1cb77e-1b3a-4dc1-9b87-da33445d2d9d" />

<img width="870" height="760" alt="image" src="https://github.com/user-attachments/assets/f14d93a8-e8ac-418e-b0ec-62e95d1c2a27" />

### Step 3: Delete VPCs

Delete the following VPCs:

- `d-vpc-saa-01-vpc`
- `d-vpc-saa-02-vpc`

---

## 📚 5. Key Takeaways

After completing this lab, we have practiced:

- Creating and configuring two independent VPCs.
- Establishing a VPC Peering Connection.
- Accepting a VPC Peering request.
- Configuring route tables for cross-VPC communication.
- Configuring Security Groups to allow ICMP traffic.
- Deploying EC2 instances in separate VPCs.
- Testing connectivity using private IP addresses and the `ping` command.
- Cleaning up AWS resources after completing the lab.

---

<p align="center">
  <b>☁️ Learn by Doing | Build • Test • Troubleshoot</b>
  <br/>
  <sub>AWS Solutions Architect Associate (SAA-C03) Labs</sub>
</p>
