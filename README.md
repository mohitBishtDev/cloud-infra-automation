# Cloud Infrastructure Automation

This demo provisions an AWS EC2 instance using Terraform and configures it with Ansible to install and start Nginx.

## Steps

1. **Terraform**  
   Initialize and apply:
   ```bash
   cd terraform
   terraform init
   terraform apply
   ```

2. **Ansible**  
   Update `inventory.ini` with your EC2 public IP and key file path, then run:
   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```

This will install Nginx on the EC2 instance.
