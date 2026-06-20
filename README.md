# Terraform Azure Application Gateway

This project demonstrates how to create an Azure Application Gateway using Terraform simple code.

## Resources Created

* Resource Group
* Virtual Network
* Subnet
* Public IP Address
* Azure Application Gateway

## Prerequisites

Before running this project, ensure the following tools are installed:

* Terraform
* Azure CLI
* Azure Subscription

Login to Azure:

```bash
az login
```

## Project Structure

```bash
11-terraform-azure-application-gateway/
│── main.tf
│── provider.tf
│── .gitignore
│── README.md
```

## Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Preview resources:

```bash
terraform plan
```

Create resources:

```bash
terraform apply -auto-approve
```

## Azure Application Gateway Configuration

* Uses Standard_v2 SKU
* Creates dedicated subnet for Application Gateway
* Configures frontend IP
* Creates backend pool
* Creates HTTP listener
* Creates routing rule
* Beginner-friendly Terraform example

## Notes

* Application Gateway requires a dedicated subnet.
* Standard_v2 SKU is recommended for production environments.
* Public IP is used to expose the Application Gateway.

## Author

Ranjeet Kumar

GitHub: https://github.com/RanjEEt007AI
