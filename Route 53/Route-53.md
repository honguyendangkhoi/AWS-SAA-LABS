Configuring ALIAS record on Route 53 of AWS
Architecture

Chúng ta sẽ xây dựng kiến trúc trên gồm 3 phần
VPC, Subnet, Load Balancer, EC2, etc...
Setting Route53: Configuring ALIAS record
Config để có thể truy cập bằng https

1. Xây dựng VPC, Subnet, Load Balancer, EC2, etc...
Để nhanh chóng xây dựng kiến trúc gồm VPC, Subnet, Load Balancer, EC2, etc... Chúng ta sẽ sử dụng CloudFormation với Template sau.

```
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
      - t3.micro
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

  #EC2 Instances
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

  # Target Group, Listener and Application  Load Balancer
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

Mô tả các resource được tạo
VPC

VPC CIDR: 10.0.0.0/16
EnableDnsSupport: true
EnableDnsHostnames: true
Subnets:

Public Subnet 1 - in AZ a with CIDR 10.0.1.0/24.
Public Subnet 2 - in AZ b with CIDR10.0.3.0/24.
Private Subnet 1 - in AZ a with CIDR 10.0.2.0/24.
Private Subnet 2 - in AZ b with CIDR 10.0.4.0/24
Internet Gateway: Attatch to VPC

Public Route Tables

Route to Internet via Internet Gateway
Routes traffic trong mạng 10.0.0.0/16
Associate with 2 public subnet
Private Route Tables

Routes traffic chỉ trong mạng 10.0.0.0/16
Associate with 2 private subnet
EC2 Instances

2 EC2 Instances in public subnet with user data to install Apache web server.
The Instances have a reference to EC2 Security group and KeyPair.
Security Groups:

EC2 Security Group: Port 22 for SSH and Port 80 open to the Load Balancer.
ELB Security Group: Port 80 open to everyone.
TargetGroup

Application Load Balancer

<img width="1243" height="625" alt="image" src="https://github.com/user-attachments/assets/86ae893b-4617-42b1-aa51-985d4fe96a83" />

<img width="1248" height="599" alt="image" src="https://github.com/user-attachments/assets/29e03cc6-1321-4056-b0af-943dda2be4e7" />

Next cho đến khi hoàn thành việc tạo Stack

<img width="1233" height="646" alt="image" src="https://github.com/user-attachments/assets/0d9e5fd4-ed6d-4e63-9467-b8ec42518992" />

<img width="1155" height="781" alt="image" src="https://github.com/user-attachments/assets/f0172aff-385a-4e32-9773-d2dcbcdbdf5b" />







2. Setting Route53: Configuring ALIAS record
Vào Console Route53 -> Hosted zones -> Click vào Hosted zone mà bạn đã tạo. (Khi mua domain tại Route53 thì default cũng sẽ dc tạo public hosted zone với tên là tên domain).

<img width="1220" height="542" alt="image" src="https://github.com/user-attachments/assets/3328ef7f-1af0-42a2-b893-ffd5cec3b7cd" />

Mặc định thì bạn cũng có sẵn 2 records

1. Chọn Create record
2. Điền thông tin record
- Record name: alb
- Alias: Enable
- Route traffic to
-   Alias to Applicationand Classic LoadBalancer
-   Load Balancer đã tạo ở trên
- Create record

<img width="1207" height="1033" alt="image" src="https://github.com/user-attachments/assets/8eea6742-e720-4736-a532-85068801a473" />

3. Truy cập http://alb.{your-domain}
<img width="1063" height="113" alt="image" src="https://github.com/user-attachments/assets/accb6923-ae8e-4d1a-81d3-092dd7d2f2dc" />

<img width="1872" height="252" alt="image" src="https://github.com/user-attachments/assets/9306dc03-778a-4b8d-b2b1-4df7717212ba" />

<img width="2153" height="219" alt="image" src="https://github.com/user-attachments/assets/81de29d5-5f10-45d7-a2c1-30d38ceea6f3" />

3. Setting subdomain sử dụng https
Để sử dụng https ta sẽ thực hiện các công việc sau:
  Add rule cho security group của ALB, cho phép access port 443 từ internet
  Create Certificate sử dụng Certificate Manager (ACM)
  Add thêm 1 Listener cho ALB

Add rule cho security group của ALB, cho phép access port 443 từ internet
<img width="1439" height="1274" alt="image" src="https://github.com/user-attachments/assets/4fa5ab12-df16-4e20-ac3f-287bb34a4395" />

<img width="1457" height="1383" alt="image" src="https://github.com/user-attachments/assets/36a17db2-82d7-4d4a-b2d1-1c5e69d14a44" />

Save changes

Create Certificate sử dụng Certificate Manager (ACM)
Tại Console của AWS Certificate Manager -> Click Request certificate -> Next

<img width="1447" height="883" alt="image" src="https://github.com/user-attachments/assets/3af80ef8-a474-440c-bcad-19f94b01f658" />

<img width="1424" height="1011" alt="image" src="https://github.com/user-attachments/assets/d4b3fa07-2d43-4877-a701-b592dc9181e6" />

<img width="2545" height="1457" alt="image" src="https://github.com/user-attachments/assets/bd427e10-7df6-48ad-924b-dda7100f302e" />

  Fully qualified domain name: alb.{your-domain}
  Validation method: DNS validation - recommended
  Nhấn Request

Click Create record on Route53
<img width="1452" height="1160" alt="image" src="https://github.com/user-attachments/assets/6315d5f6-a144-4883-a82f-e3bcc838c721" />

<img width="1419" height="715" alt="image" src="https://github.com/user-attachments/assets/b02869ca-12c3-4eeb-a5be-606368200e77" />

<img width="1482" height="1406" alt="image" src="https://github.com/user-attachments/assets/fd848c0d-a3a7-4917-90af-41ab4593b5c7" />

Quay về lại trang Certificates, Nếu Status vẫn chưa ở trang thái Issued thì bạn đợi tầm vài giây hoặc nhấn refresh

Vậy là đã hoàn thành bước tạo Certificate

Add thêm 1 Listener cho ALB

Vào Console EC2 -> Load balancers -> Chọn d-alb-DVA-web-server-alb. Click Tab Listeners and rules -> Add listener

<img width="1482" height="1439" alt="image" src="https://github.com/user-attachments/assets/410dd5a8-75cd-4994-b0f2-475af6838e1b" />

Setting như hình: (Chọn Protocol, Target group, Certificate (from ACM))

<img width="1424" height="1362" alt="image" src="https://github.com/user-attachments/assets/e712b703-965c-4738-9959-c1ccc17bc33f" />

<img width="1419" height="1393" alt="image" src="https://github.com/user-attachments/assets/b4f38af1-5879-49a0-a9eb-b160c56c07c8" />

Nhấn Add và kết quả chúng ta đã thêm 1 Listener

Truy cập https://alb.{your-domain}

<img width="1400" height="1655" alt="image" src="https://github.com/user-attachments/assets/b99d4505-b292-4b29-a1eb-b342b677ae81" />

Vào Application Load Balancer → Delete Load Balancer đã tạo
<img width="1400" height="1354" alt="image" src="https://github.com/user-attachments/assets/32841462-306b-4d77-9386-b56aed44e6f6" />

Delete rule https của ALB Security group
<img width="1401" height="1448" alt="image" src="https://github.com/user-attachments/assets/a2a07d7c-352b-4e74-86e5-ef91c064d2bd" />

<img width="1400" height="1434" alt="image" src="https://github.com/user-attachments/assets/2e46b371-1180-4db5-99b6-725c21eaca44" />

Delete Certificate
<img width="1400" height="1439" alt="image" src="https://github.com/user-attachments/assets/a7bdfb2b-9229-4add-810b-301179bdda40" />

Delete 2 record trong hosted zone
<img width="1400" height="1432" alt="image" src="https://github.com/user-attachments/assets/0c9bd329-e0c4-4aee-82d0-cdf97d579564" />

Delete CloudFormation Template
<img width="1400" height="1495" alt="image" src="https://github.com/user-attachments/assets/7518dfbb-64b1-4fd3-b65b-0d24af554243" />

