# Goal: Explore Kafka, run performance test, document results.


## Installation:
## Environment: 
* Mac - Dev environment - 10.15.3 
* IDE - IntelliJ 2019.3
* Build - Maven 
* Ec2 - t2.micro
* Ubuntu - Ubuntu 18.04.3 LTS, Release:	18.04, Codename:	bionic 
_command: lsb_release -a_


Excerpts: I have 15 years of experience with multiple messaging systems, starting with Tibco, Tibco JMS, SonicMQ, WebsphereMQ, Informatica (LBM/29West) UME, Ionic. I have recently explored the AmazonMQ service. All except Informatica UME are TCP based systems with brokers, whereas UME is multicast. The highest performance was exhibited by UME because it is brokerless and the message duplication happens at the switch layer. We routinely exercised and used the system with 30+ sources (receivers) and 200+ receivers (senders). Thus, it is interesting to see how the Kafka performs.

Steps:
1. Downloaded the zip file from: https://www.apache.org/info/verification.html
2. Started a separate Ec2 instance where I plan to host the Kafka broker

Problem:
ubuntu@ip-172-31-21-208:~$ gpg --import KEYS
gpg: can't open 'KEYS': No such file or directory
gpg: Total number processed: 0

Solution: Resolved to checking the hash on the file
ubuntu@ip-172-31-21-208:~$ sha256sum kafka_2.12-2.5.0.tgz 
4a857fe348e39d1cefa71bc4f61da9ffa59efbb1ff79d41709dc3dbca5f04baf  kafka_2.12-2.5.0.tgz
ubuntu@ip-172-31-21-208:~$ gpg --print-md SHA256 kafka_2.12-2.5.0.tgz 
kafka_2.12-2.5.0.tgz: 4A857FE3 48E39D1C EFA71BC4 F61DA9FF A59EFBB1 FF79D417
                      09DC3DBC A5F04BAF
ubuntu@ip-172-31-21-208:~$ 
