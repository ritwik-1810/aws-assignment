I designed one VPC to logically isolate the network. Inside the VPC, I created four subnets — two public and two private — each placed in different availability zones for high availability. Public subnets are attached to an Internet Gateway to allow inbound/outbound internet access. Private subnets route outbound traffic through a NAT Gateway placed in a public subnet so they can access the internet securely. The CIDR ranges were selected from the RFC1918 private IP space and structured to avoid overlaps, making the network scalable and easy to manage.


| Resource             | CIDR Block    | Reason                                                 |
| -------------------- | ------------- | ------------------------------------------------------ |
| **VPC**              | `10.0.0.0/16` | Large range with 65,536 IPs; scalable for future tasks |
| **Public Subnet 1**  | `10.0.1.0/24` | Clean /24 block (256 IPs), AZ1                         |
| **Public Subnet 2**  | `10.0.2.0/24` | Same size, separated by AZ, AZ2                        |
| **Private Subnet 1** | `10.0.3.0/24` | Used for EC2/RDS without internet exposure             |
| **Private Subnet 2** | `10.0.4.0/24` | Same as above, placed in second AZ                     |


## Screenshots

### VPC
![VPC](VCP.png)

### Subnets
![Subnets](Subnet.png)

### Public Route Table
![PublicRT](RouteTable.png)

### Private Route Table
![PrivateRT](RouteTable.png)

### Internet Gateway
![IGW](InternetGateway.png)

### NAT Gateway
![NATGW](NATgateway.png)
