1. How can one host within a VPC any services that need to be public?
* To make a service from an instance within the VPC publicly accessible, an internet gateway must be configured for the VPC. The internet gateway is a service that allows instances within the VPC to communicate with the public internet, allowing services to be accessed from outside the VPC. Once the internet gateway is configured, you can associate a public IP address with an instance within the VPC to make it publicly accessible.

2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?



3. What are the trade-offs of using a VPC vs traditional infrastructure?