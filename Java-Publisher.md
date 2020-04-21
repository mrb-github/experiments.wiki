Main goal is to start a sender that will send a series of messages.

1. It was easy enough to get started with Spring boot.
2. Then modified the publisher -- See the modified code below
3. Since the my dev environment is on a Mac, I had to remotely connect for testing directly from my IDE
4. So I opened up the port 9902 
The security group would look like this:
Custom TCP	TCP	9092	0.0.0.0/0	Kafka
Custom TCP	TCP	9092	::/0	Kafka
5. Still I couldn't connect from the MAC to my EC2 instance of Kafka. See resolution below
6. After resolution, we are able to send messages! Tested with local console receiver on the Ec2 instance.



