Looking at the basic architecture reminded me of the SonicMQ configuration. We went through almost 6 months of evaluation before selecting SonicMQ followed by deployment and maintenance over the next decade.

The bane of any Java based server is the JVM itself. We had to constantly increase the XMS/XMX on the JVM to get more performance. The clustering and high availability with Kafka will be very similar. We had a clustered broker instance in each environment. Each topic structure was

Main Business Component.Sub Business Component.Environment.Pub/Sub topic

This segregation allowed a clean separation and any component deployed inadvertently in the wrong environment didn't affect other senders/listers.

One of the most important aspects to watch out if you embed the sender/receiver in your DB or other sensitive subsystem is corruption. Extreme caution and thorough testing need to be conducted before deploying such deployment to Production.