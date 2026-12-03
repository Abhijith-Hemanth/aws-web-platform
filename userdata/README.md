#!/bin/bash

# Update system
dnf update -y

# Install Nginx and Git
dnf install -y nginx git

# Enable and start Nginx
systemctl enable nginx
systemctl start nginx

# Clone GitHub repository
cd /tmp
git clone https://github.com/Abhijith-Hemanth/aws-web-platform.git

# Remove default Nginx page
rm -rf /usr/share/nginx/html/*

# Copy website files
cp -r /tmp/aws-web-platform/website/* /usr/share/nginx/html/

# Set permissions
chown -R nginx:nginx /usr/share/nginx/html
chmod -R 755 /usr/share/nginx/html

# Restart Nginx
systemctl restart nginx