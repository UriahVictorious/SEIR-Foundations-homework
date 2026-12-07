# Lesson 4 Notes: Vincent Woods

## How I put each EC2 in a different public subnet

My VPC is `10.170.0.0/16`, with public subnets A, B and C at `10.170.1.0/24`, `10.170.2.0/24` and `10.170.3.0/24`, one in each of us-east-1a, us-east-1b and us-east-1c. I chose the VPC and the subnet in the **Network settings** section of the **Launch instance** wizard. There I clicked **Edit**, picked my own VPC from the **VPC** dropdown (not the default VPC), and then picked the subnet from the **Subnet** dropdown. For instance A I selected Public Subnet A (`10.170.1.0/24`, us-east-1a), for instance B I selected Public Subnet B (`10.170.2.0/24`, us-east-1b), and for instance C I selected Public Subnet C (`10.170.3.0/24`, us-east-1c). Each instance therefore landed in a different public subnet and a different AZ, and the private IP shown on each class lab page falls inside the matching subnet.

To get a public IPv4 address, I set **Auto-assign public IP** to **Enable** in the Network settings of each launch. The subnet-level auto-assign setting is not what gave the address; I had to enable it on the instance launch itself.

Before the port 80 page would load at the Public IPv4 DNS name, several things had to be in place:

- The **VPC** itself, with **DNS hostnames** turned on so the instances get a Public IPv4 DNS name.
- An **Internet Gateway** attached to my VPC.
- A **public route table** with `0.0.0.0/0 -> my IGW`, associated with all three public subnets.
- A **security group in my VPC** that allows HTTP (port 80).
- An instance with a **public IPv4 address** in each public subnet, with the User Data script finished running.

Two things went wrong. First, on my first EC2 (AZ A) I forgot to enable **Auto-assign public IP**, so it came back with an error. I deleted that instance and launched it again with the setting enabled, and the next ones were launched correctly. Second, my first screenshots used the raw IP address in the address bar instead of the Public IPv4 DNS name. I fixed that by copying the **Public IPv4 DNS** from **EC2 -> Instances -> Details**, typing `http://` in front of it myself, and then retaking all three screenshots with the DNS name in the address bar and the clock visible.
