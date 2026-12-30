# Deploying Web Application Using Ansible

## Project Overview
Simplilearn DevOps Course-end Project 1.

Automated deployment of XYZ Pvt Ltd's sample
blogging website using Ansible and Nginx on AWS EC2.

## Technologies Used
- AWS EC2
- Ubuntu Linux
- Ansible
- Nginx
- YAML
- Jinja2
- SSH
- HTML, CSS and JavaScript
- Git and GitHub

## Architecture
Ansible Control Node -> SSH -> Nginx Managed Node

## Deployment

Update inventory.ini with your server details.

Test connectivity:
    ansible -i inventory.ini webservers -m ping

Validate syntax:
    ansible-playbook -i inventory.ini playbook.yml --syntax-check

Deploy:
    ansible-playbook -i inventory.ini playbook.yml

## Results
- Automated Nginx installation
- Automated website deployment
- Successful public website access
- Successful idempotency verification

Second playbook execution:
- Successful tasks: 9
- Changed: 0
- Unreachable: 0
- Failed: 0

## Author
Antony Vijay
