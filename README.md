# AWS High Availability Static Website

![AWS](https://img.shields.io/badge/Platform-AWS-FF9900?logo=amazonaws&logoColor=white)
![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-blue)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A portfolio project demonstrating a highly available static website design on AWS. An Application Load Balancer distributes incoming requests through a target group to Nginx web servers on EC2 instances managed by an Auto Scaling Group.

> **Repository scope:** This repository contains the static website and project documentation. It does not currently include AWS infrastructure configuration or an EC2 bootstrap script. The deployment steps below describe how to implement the architecture in an AWS account.

## Project Overview

This project presents the design and front-end experience for hosting a static website with redundant web servers. The website is built with HTML, CSS, and JavaScript. In the AWS design, an Application Load Balancer routes requests to healthy EC2 instances, while an Auto Scaling Group manages the instance fleet.

## Architecture Diagram

```mermaid
flowchart TD
    Internet --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]
    ALB --> TG[Target Group]
    TG --> ASG[Auto Scaling Group]
    ASG --> EC2A[EC2 Instance 1<br/>Nginx static website]
    ASG --> EC2B[EC2 Instance 2<br/>Nginx static website]
```

## Request Flow

1. A visitor sends a request from the internet.
2. The Internet Gateway provides the path into the AWS network hosting the application.
3. The Application Load Balancer receives the request and forwards it to the target group.
4. The target group directs the request to a healthy EC2 instance managed by the Auto Scaling Group.
5. Nginx on that instance serves the static website files.
6. The second EC2 instance provides another web server target for availability.

## AWS Services Used

- **Internet Gateway** — provides internet connectivity to the application entry point.
- **Application Load Balancer** — receives incoming web requests and distributes them to registered targets.
- **Target Group** — holds the EC2 targets and checks their health for routing.
- **Auto Scaling Group** — manages the EC2 instance fleet used by the target group.
- **Amazon EC2** — runs the Nginx web servers that serve the static website.

## Folder Structure

```text
.
├── README.md
├── LICENSE
├── architecture/
│   └── README.md       # Guidance for architecture diagrams and notes
├── screenshots/
│   └── README.md       # Guidance for project screenshots
├── userdata/
│   └── README.md       # Guidance for future EC2 bootstrap scripts
└── website/
    ├── index.html      # Static website page
    ├── assets/         # Reserved for static assets
    ├── images/         # Reserved for images
    ├── css/
    │   └── style.css   # Website styles
    └── js/
        └── script.js   # Navigation and page interactions
```

## Features

- Responsive single-page portfolio website.
- Project sections covering architecture, AWS services, features, and deployment workflow.
- Mobile navigation menu with keyboard dismissal and accessible state attributes.
- Scroll-aware navigation, reveal-on-scroll effects, and a back-to-top control.
- Static front end served by Nginx in the documented AWS design.
- No build process or third-party JavaScript dependencies.

## Deployment Workflow

```mermaid
flowchart LR
    Files[Website files] --> Nginx1[Nginx on EC2 Instance 1]
    Files --> Nginx2[Nginx on EC2 Instance 2]
    ASG[Auto Scaling Group] --> Nginx1
    ASG --> Nginx2
    Nginx1 --> TG[Target Group]
    Nginx2 --> TG
    Internet[Internet] --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]
    ALB --> TG
```

Publish the same website version to both EC2 instances and configure the target group to check the website endpoint. The Auto Scaling Group maintains the instances registered as targets. The repository currently has no deployment script, so publishing files and configuring AWS resources are manual steps.

## Prerequisites

- An AWS account with permission to create and configure the services listed above.
- An AWS network and subnet setup that supports the Internet Gateway and Application Load Balancer placement.
- The website files from this repository.
- Two EC2 instances configured to run Nginx and serve the website files.
- Familiarity with the AWS Management Console or AWS resource configuration.

## Step-by-Step Deployment

1. **Prepare the website files.** Use the contents of the `website/` directory. Confirm that `index.html` loads the stylesheet and JavaScript from their relative paths.
2. **Prepare the AWS network.** Use an AWS network with an Internet Gateway and suitable subnet placement for the public Application Load Balancer and EC2 application instances.
3. **Create the EC2 web servers.** Launch two EC2 instances, install Nginx, and publish the same `website/` files to each instance's Nginx document root.
4. **Create the target group.** Configure it for the instances and the port used by Nginx. Set its health check path to a page served by the site, such as `/`.
5. **Create the Auto Scaling Group.** Configure it to manage the EC2 instances and register them with the target group. Set the desired capacity to at least two instances.
6. **Create the Application Load Balancer.** Place it in the appropriate subnets and connect its listener to the target group.
7. **Verify target health.** Confirm that both EC2 instances pass the target group's health checks.
8. **Open the website.** Visit the Application Load Balancer's DNS name and confirm that the static website loads.

The exact console options depend on the AWS account and network configuration. Review access rules, instance sizing, and expected costs before deployment.

## Screenshots

Add screenshots to the `screenshots/` directory and replace these placeholders with the corresponding image files.

![Website homepage screenshot](screenshots/website-home.png)

![AWS deployment screenshot](screenshots/aws-deployment.png)

## Future Improvements

- Add an EC2 user data script to install Nginx and publish the website during instance launch.
- Add infrastructure as code to make the AWS architecture repeatable.
- Add HTTPS and a custom domain for secure, branded access.
- Add CloudWatch monitoring and alarms for the load balancer and EC2 fleet.
- Add an automated deployment pipeline for publishing website changes.
- Add screenshots showing the website and AWS deployment.

## Author

**Abhijith Hemanth**

## License

This project is released under the [MIT License](LICENSE).
