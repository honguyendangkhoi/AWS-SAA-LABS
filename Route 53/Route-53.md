# ☁️ Configuring ALIAS Record on AWS Route 53

## 🏗️ Architecture Overview

In this hands-on lab, we will build and configure a complete AWS web architecture divided into **3 core parts**:

1. 🌐 **Infrastructure Provisioning:** Build a VPC, Public/Private Subnets, Internet Gateway, Route Tables, Security Groups, Application Load Balancer (ALB), and EC2 web servers.
2. 🧭 **Route 53 Configuration:** Configure an **ALIAS record** pointing a custom subdomain to the Application Load Balancer.
3. 🔒 **HTTPS Setup:** Secure the subdomain with SSL/TLS using AWS Certificate Manager (ACM) and an HTTPS Listener on the ALB.

---

## 1. 🏗️ Provisioning VPC, Subnets, Load Balancer, and EC2

To rapidly deploy the VPC, Subnets, Load Balancer, EC2 instances, and related networking components, we will use **AWS CloudFormation** with the template below:

```yaml
AWSTemplateFormatVersion: 2010-09-09
Description: Create VPC, ALB, EC2 Stack

Parameters:
  KeyName:
    Description: Key Pair for EC2
    Type: 'AWS::EC2::KeyPair::KeyName'

  InstanceType:
    Description: EC2 Instance Type
    Type: String
    Default: t3.micro
    AllowedValues:
      - t3.micro
      - t2.small
      - t2.medium
      - t3.small
      - t3.medium
    ConstraintDescription: Must be a valid EC2 instance type

  LatestAmiId:
    Description: Latest Amazon Linux 2023 AMI ID (automatically resolved)
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: d-vpc-DVA-001

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: d-igw-DVA-001

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: d-vpc-DVA-001-subnet-public1

  PrivateSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.2.0/24
      MapPublicIpOnLaunch: false
      AvailabilityZone: !Select [0, !GetAZs '']
      Tags:
        - Key: Name
          Value: d-vpc-DVA-001-subnet-private1

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.3.0/24
      AvailabilityZone: !Select [1, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: d-vpc-DVA-001-subnet-public2

  PrivateSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.4.0/24
      AvailabilityZone: !Select [1, !GetAZs '']
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: d-vpc-DVA-001-subnet-private2

  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: d-vpc-DVA-001-rtb-public

  PublicRoute:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  PublicSubnetRouteTableAssociation1:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet1
      RouteTableId: !Ref PublicRouteTable

  PublicSubnetRouteTableAssociation2:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet2
      RouteTableId: !Ref PublicRouteTable

  PrivateRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: d-vpc-DVA-001-rtb-private

  PrivateSubnetRouteTableAssociation1:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnet1
      RouteTableId: !Ref PrivateRouteTable

  PrivateSubnetRouteTableAssociation2:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnet2
      RouteTableId: !Ref PrivateRouteTable

  # EC2 Instances
  EC2Instance1:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !Ref InstanceType
      Tags:
        - Key: Name
          Value: d-ec2-DVA-web-server-01
      SecurityGroupIds:
        - !Ref EC2SecurityGroup
      SubnetId: !Ref PublicSubnet1
      KeyName: !Ref KeyName
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          yum update -y
          yum install -y httpd
          systemctl start httpd
          systemctl enable httpd
          echo "<h1>Hello from $(hostname -f) in AZ A</h1>" > /var/www/html/index.html

  EC2Instance2:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !Ref InstanceType
      Tags:
        - Key: Name
          Value: d-ec2-DVA-web-server-02
      SecurityGroupIds:
        - !Ref EC2SecurityGroup
      SubnetId: !Ref PublicSubnet2
      KeyName: !Ref KeyName
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          yum update -y
          yum install -y httpd
          systemctl start httpd
          systemctl enable httpd
          echo "<h1>Hello from $(hostname -f) in AZ B</h1>" > /var/www/html/index.html

  # EC2 and ALB Security Groups
  ELBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: ELB Security Group
      GroupName: d-sg-DVA-ALB
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: d-sg-DVA-ALB
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  EC2SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow access from ALB
      GroupName: d-sg-DVA-web-server
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: d-sg-DVA-web-server
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          SourceSecurityGroupId:
            Fn::GetAtt:
              - ELBSecurityGroup
              - GroupId
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0

  # Target Group, Listener and Application Load Balancer
  EC2TargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      HealthCheckIntervalSeconds: 30
      HealthCheckProtocol: HTTP
      HealthCheckTimeoutSeconds: 15
      HealthyThresholdCount: 2
      Matcher:
        HttpCode: '200'
      Name: d-tg-DVA-web-server
      Port: 80
      Protocol: HTTP
      TargetGroupAttributes:
        - Key: deregistration_delay.timeout_seconds
          Value: '20'
      Targets:
        - Id: !Ref EC2Instance1
          Port: 80
        - Id: !Ref EC2Instance2
          Port: 80
      UnhealthyThresholdCount: 3
      VpcId: !Ref VPC

  ALBListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref EC2TargetGroup
      LoadBalancerArn: !Ref ApplicationLoadBalancer
      Port: 80
      Protocol: HTTP

  ApplicationLoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: d-alb-DVA-web-server-alb
      Scheme: internet-facing
      Subnets:
        - !Ref PublicSubnet1
        - !Ref PublicSubnet2
      SecurityGroups:
        - !GetAtt ELBSecurityGroup.GroupId
```

<img width="1237" height="537" alt="image" src="https://github.com/user-attachments/assets/e621926c-6692-40cd-873d-c3a0c3a43d49" />

<img width="1247" height="538" alt="image" src="https://github.com/user-attachments/assets/ae28bbc9-7406-4387-b943-e9902fef37b9" />

<img width="1225" height="513" alt="image" src="https://github.com/user-attachments/assets/b49fa986-4b43-46bf-b441-5d0562ca3adb" />

### 📋 Provisioned Resources Breakdown

* **🌐 VPC (`d-vpc-DVA-001`):**
  * **VPC CIDR:** `10.0.0.0/16`
  * **EnableDnsSupport:** `true`
  * **EnableDnsHostnames:** `true`
* **🔀 Subnets:**
  * **Public Subnet 1:** Availability Zone `a` — CIDR `10.0.1.0/24`
  * **Public Subnet 2:** Availability Zone `b` — CIDR `10.0.3.0/24`
  * **Private Subnet 1:** Availability Zone `a` — CIDR `10.0.2.0/24`
  * **Private Subnet 2:** Availability Zone `b` — CIDR `10.0.4.0/24`
* **🚪 Internet Gateway (`d-igw-DVA-001`):** Attached to the VPC.
* **🗺️ Public Route Table (`d-vpc-DVA-001-rtb-public`):**
  * Routes outbound internet traffic (`0.0.0.0/0`) via the Internet Gateway.
  * Routes internal traffic within `10.0.0.0/16`.
  * Associated with both Public Subnets.
* **🔒 Private Route Table (`d-vpc-DVA-001-rtb-private`):**
  * Routes traffic strictly within the local network (`10.0.0.0/16`).
  * Associated with both Private Subnets.
* **🖥️ EC2 Instances (`d-ec2-DVA-web-server-01` & `02`):**
  * Two EC2 instances deployed in the public subnets, using User Data scripts to install and start the Apache web server (`httpd`).
  * Configured with `EC2SecurityGroup` and the selected `KeyPair`.
* **🛡️ Security Groups:**
  * **EC2 Security Group (`d-sg-DVA-web-server`):** Allows port `22` for SSH and port `80` exclusively from the Load Balancer.
  * **ELB Security Group (`d-sg-DVA-ALB`):** Allows inbound HTTP traffic on port `80` from everyone (`0.0.0.0/0`).
* **🎯 Target Group (`d-tg-DVA-web-server`)**
* **⚖️ Application Load Balancer (`d-alb-DVA-web-server-alb`)**

<img width="1243" height="625" alt="image" src="https://github.com/user-attachments/assets/86ae893b-4617-42b1-aa51-985d4fe96a83" />

<img width="1248" height="599" alt="image" src="https://github.com/user-attachments/assets/29e03cc6-1321-4056-b0af-943dda2be4e7" />

➡️ Click **Next** through the remaining wizard steps until the CloudFormation stack creation completes:

<img width="1233" height="646" alt="image" src="https://github.com/user-attachments/assets/0d9e5fd4-ed6d-4e63-9467-b8ec42518992" />

<img width="1155" height="781" alt="image" src="https://github.com/user-attachments/assets/f0172aff-385a-4e32-9773-d2dcbcdbdf5b" />

---

## 2. 🧭 Setting Up Route 53: Configuring an ALIAS Record

Navigate to **AWS Console** → **Route 53** → **Hosted zones** → Click on the Hosted zone you created.

> 💡 **Note:** When you register a domain directly through Route 53, a public hosted zone matching your domain name is automatically created by default.

<img width="1220" height="542" alt="image" src="https://github.com/user-attachments/assets/3328ef7f-1af0-42a2-b893-ffd5cec3b7cd" />

By default, your hosted zone already contains **2 initial records** (`NS` and `SOA`).

1. Click **Create record**.
2. Configure the record details as follows:
   * **Record name:** `alb`
   * **Alias:** Toggle **Enable**
   * **Route traffic to:**
     * Select **Alias to Application and Classic Load Balancer**
     * Choose the AWS Region and select the **Load Balancer** created in Step 1
   * Click **Create records**.

<img width="1207" height="1033" alt="image" src="https://github.com/user-attachments/assets/8eea6742-e720-4736-a532-85068801a473" />

3. Open your browser and access `http://alb.{your-domain}`:

<img width="1063" height="113" alt="image" src="https://github.com/user-attachments/assets/accb6923-ae8e-4d1a-81d3-092dd7d2f2dc" />

<img width="1872" height="252" alt="image" src="https://github.com/user-attachments/assets/9306dc03-778a-4b8d-b2b1-4df7717212ba" />

<img width="2153" height="219" alt="image" src="https://github.com/user-attachments/assets/81de29d5-5f10-45d7-a2c1-30d38ceea6f3" />

---

## 3. 🔒 Configuring the Subdomain with HTTPS

To enable encrypted **HTTPS** traffic on your subdomain, perform the following three tasks:

* 🛡️ Add an inbound rule to the ALB Security Group allowing port `443` from the internet.
* 📜 Request an SSL/TLS Certificate via **AWS Certificate Manager (ACM)**.
* 🎧 Add an **HTTPS Listener** to the ALB.

### 🛡️ Step 3.1: Add an Inbound Rule for Port 443 on the ALB Security Group

Open the ALB Security Group (`d-sg-DVA-ALB`) and add an inbound rule allowing **HTTPS (port 443)** from the internet:

<img width="1439" height="1274" alt="image" src="https://github.com/user-attachments/assets/4fa5ab12-df16-4e20-ac3f-287bb34a4395" />

<img width="1457" height="1383" alt="image" src="https://github.com/user-attachments/assets/36a17db2-82d7-4d4a-b2d1-1c5e69d14a44" />

✅ Click **Save changes**.

### 📜 Step 3.2: Create an SSL/TLS Certificate via AWS Certificate Manager (ACM)

In the **AWS Certificate Manager (ACM)** Console → Click **Request certificate** → **Next**:

<img width="1447" height="883" alt="image" src="https://github.com/user-attachments/assets/3af80ef8-a474-440c-bcad-19f94b01f658" />

<img width="1424" height="1011" alt="image" src="https://github.com/user-attachments/assets/d4b3fa07-2d43-4877-a701-b592dc9181e6" />

<img width="2545" height="1457" alt="image" src="https://github.com/user-attachments/assets/bd427e10-7df6-48ad-924b-dda7100f302e" />

* **Fully qualified domain name:** `alb.{your-domain}`
* **Validation method:** `DNS validation - recommended`
* Click **Request**

Click **Create records in Route 53** to automatically add the domain validation CNAME record:

<img width="1452" height="1160" alt="image" src="https://github.com/user-attachments/assets/6315d5f6-a144-4883-a82f-e3bcc838c721" />

<img width="1419" height="715" alt="image" src="https://github.com/user-attachments/assets/b02869ca-12c3-4eeb-a5be-606368200e77" />

<img width="1482" height="1406" alt="image" src="https://github.com/user-attachments/assets/fd848c0d-a3a7-4917-90af-41ab4593b5c7" />

Return to the **Certificates** page. If the **Status** is not yet **Issued**, wait a few seconds and click **Refresh**.

✅ The SSL/TLS Certificate creation is now complete!

### 🎧 Step 3.3: Add an HTTPS Listener to the ALB

Navigate to **EC2 Console** → **Load Balancers** → Select `d-alb-DVA-web-server-alb`. Open the **Listeners and rules** tab → Click **Add listener**:

<img width="1482" height="1439" alt="image" src="https://github.com/user-attachments/assets/410dd5a8-75cd-4994-b0f2-475af6838e1b" />

Configure the listener settings as shown below (select **Protocol** `HTTPS : 443`, **Target group**, and **Certificate (from ACM)**):

<img width="1424" height="1362" alt="image" src="https://github.com/user-attachments/assets/e712b703-965c-4738-9959-c1ccc17bc33f" />

<img width="1419" height="1393" alt="image" src="https://github.com/user-attachments/assets/b4f38af1-5879-49a0-a9eb-b160c56c07c8" />

✅ Click **Add** to finish adding the new HTTPS listener.

### 🌐 Step 3.4: Verify HTTPS Access

Open your browser and visit `https://alb.{your-domain}`:

<img width="1400" height="1655" alt="image" src="https://github.com/user-attachments/assets/b99d4505-b292-4b29-a1eb-b342b677ae81" />

---

## 4. 🧹 Clean Up Resources

To avoid ongoing AWS charges, delete the provisioned resources in the following order:

### 🗑️ 1. Delete the Application Load Balancer

Go to **EC2** → **Load Balancers** → Delete the Load Balancer you created (`d-alb-DVA-web-server-alb`):

<img width="1400" height="1354" alt="image" src="https://github.com/user-attachments/assets/32841462-306b-4d77-9386-b56aed44e6f6" />

### 🗑️ 2. Delete the HTTPS Rule from the ALB Security Group

Remove the manually added inbound rule for port `443` on `d-sg-DVA-ALB`:

<img width="1401" height="1448" alt="image" src="https://github.com/user-attachments/assets/a2a07d7c-352b-4e74-86e5-ef91c064d2bd" />

<img width="1400" height="1434" alt="image" src="https://github.com/user-attachments/assets/2e46b371-1180-4db5-99b6-725c21eaca44" />

### 🗑️ 3. Delete the ACM Certificate

Open **AWS Certificate Manager (ACM)** and delete the certificate created for `alb.{your-domain}`:

<img width="1400" height="1439" alt="image" src="https://github.com/user-attachments/assets/a7bdfb2b-9229-4add-810b-301179bdda40" />

### 🗑️ 4. Delete the 2 Records in the Route 53 Hosted Zone

Open **Route 53** → **Hosted zones** → Select and delete both records (`A` Alias record and `CNAME` validation record):

<img width="1400" height="1432" alt="image" src="https://github.com/user-attachments/assets/0c9bd329-e0c4-4aee-82d0-cdf97d579564" />

### 🗑️ 5. Delete the CloudFormation Stack

Open **CloudFormation** → **Stacks** → Select your stack and click **Delete** to tear down the remaining infrastructure:

<img width="1400" height="1495" alt="image" src="https://github.com/user-attachments/assets/7518dfbb-64b1-4fd3-b65b-0d24af554243" />
