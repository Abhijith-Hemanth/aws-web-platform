# EC2 user data

Place EC2 launch-time bootstrap scripts in this directory. Scripts for this project may install and configure a web server, retrieve a pinned website revision, and publish the files for the Application Load Balancer target group health check.

Do not commit AWS credentials or other secrets. Document required instance roles, packages, ports, and configuration inputs with each script.
