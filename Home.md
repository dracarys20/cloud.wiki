# AWS TASK 1

# 1. EC2 

## a. Create an EC2 Instance with multiple disks, NIC (Can be in same or Different Network)

1. Login to AWS, in EC2, Click on Launch an instance
![image1](https://github.com/dracarys20/cloud/assets/56256359/08f7cd87-dd8c-4a2f-ac9e-febcc19a6133)

2. Add name, select additional tags to display on your instance name if needed
![image2](https://github.com/dracarys20/cloud/assets/56256359/95c904ad-1bd2-497e-9d2b-65113d6127bb)

3. Select the Amazon Machine Image and instance type (compute, memory, storage and network)
![image3](https://github.com/dracarys20/cloud/assets/56256359/c38ec05c-e334-4030-b322-16e8a3634f67)

4. Generate a key pair.
![image4](https://github.com/dracarys20/cloud/assets/56256359/62ca4a7f-62b9-4ac8-add1-6eee3b4e7bb2)

5. Select network settings and security group, create one if you need custom.
![image5](https://github.com/dracarys20/cloud/assets/56256359/cca8bf0f-a0dc-4fcf-95d5-6522d23723ce)

5.1. edit advanced network config to add one or more NIC
![image21](https://github.com/dracarys20/cloud/assets/56256359/7a215b43-eb7a-4e7c-bd6e-b5cb9d03376b)

6. Select preferred storages and launch the instance.
![image6](https://github.com/dracarys20/cloud/assets/56256359/b4ae4fac-2e90-407d-9158-0f982fd686c9)

7. Instance is created and running
![image7](https://github.com/dracarys20/cloud/assets/56256359/31013566-f43d-468b-9f3a-389932aeda9f)

## b. Assign an elastic IP to the EC2 Instance
1. Go to Elastic IPs and select Allocated IP Address
![image8](https://github.com/dracarys20/cloud/assets/56256359/00beb13b-123e-495a-855d-ebf7be676b08)

2. Allocate Elastic IP
![image9](https://github.com/dracarys20/cloud/assets/56256359/90380955-37a3-43f2-98b3-47c99f1efb3f)

3. IP is created, now associate it to an instance
![image10](https://github.com/dracarys20/cloud/assets/56256359/cff1f6a1-c29a-4f92-a828-9540a8bb248d)

4. Select the running instance
![image11](https://github.com/dracarys20/cloud/assets/56256359/7e7f916e-20b6-48e4-ae88-ce28b5e2a50f)

5. Elastic IP is assigned
![image12](https://github.com/dracarys20/cloud/assets/56256359/aafe914e-c097-4445-8270-ec98010a3f70)

## c. Use cloud-init / userdata to configure instance at the time of startup
1. Stop instance and click edit user data under instance settings from action drop-down box
![image13](https://github.com/dracarys20/cloud/assets/56256359/ab1c5d5b-7a87-40fc-b01a-881a5ad7ca9f)

2. adding script to install and enable httpd
![image14](https://github.com/dracarys20/cloud/assets/56256359/d64133ab-b89b-428a-bd0b-564210a8b913)

3.system log
 

## d. Recover EC2 instance from a lost SSH Key
1. Select create image under actions drop-down box
![image15](https://github.com/dracarys20/cloud/assets/56256359/47fa56c5-c5be-46fc-8a00-c305e7a6d092)

2. Enter image name, storage inclusion and create
![image16](https://github.com/dracarys20/cloud/assets/56256359/f44e1243-888c-4114-89da-590743dfac09)

3. Launch a new EC2 instance using the created image(AMI)
![image17](https://github.com/dracarys20/cloud/assets/56256359/87fc736b-f197-45af-9f39-6ea9cda25ff9)

3.1 Name the new instance, create new key pair, allow ssh in your security group rule and launch.
![image18](https://github.com/dracarys20/cloud/assets/56256359/c3435132-3d7c-431c-a617-ab456967d6e9)

3.2 Instance created
![image19](https://github.com/dracarys20/cloud/assets/56256359/c43e4ea9-65e6-4159-bad0-820e7abb7832)

3.3 Ssh check
![image20](https://github.com/dracarys20/cloud/assets/56256359/e88c4375-0b77-46a3-acf9-f15a8c08a6b3)

## e. Take a snapshot, restore it
![image22](https://github.com/dracarys20/cloud/assets/56256359/2fc6f204-318c-4a5a-8420-d8feb42b2961)

1. Once snapshot created, create a volume out of it.
![image23](https://github.com/dracarys20/cloud/assets/56256359/ce161301-7811-4439-845e-fc55d625262f)

2. Review configs and create volume.
![image24](https://github.com/dracarys20/cloud/assets/56256359/0885493f-4605-4456-b598-ae2e497c013c)

3. Attach the new volume to our instance to restore it.
![image25](https://github.com/dracarys20/cloud/assets/56256359/9eddb84a-74b3-4e69-be96-9dbbbf684f1b)

4. It's attached to the instance
![image26](https://github.com/dracarys20/cloud/assets/56256359/9015b826-cdf0-48cb-8b68-6cb90dc1153a)

## f. Create a AMI and use it to launch the instance
Follow the same procedures we performed for d


# 2. VPC

## a. Create a new VPC




