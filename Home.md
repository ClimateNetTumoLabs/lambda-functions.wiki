# ⚡ ClimateNet Lambda Functions Wiki

Welcome to the **ClimateNet Lambda Functions** wiki! This repository houses the AWS Lambda functions, database integrations, and automated provisioning scripts that support the main ClimateNet Django backend and IoT telemetry network.

---

## 🗺️ System & Repository Overview

This repository contains helper services, integrations, and serverless functions that connect and support our backend:

| Component / Directory | Trigger Type | Target Service | Purpose / Action |
| :--- | :--- | :--- | :--- |
| **`climate_net_api`** | HTTP Request (API Gateway) | AWS RDS (PostgreSQL) | Retrieves historical and real-time climate data from the database. |
| **`data_to_rds`** | MQTT Messages (IoT Core) | AWS RDS (PostgreSQL) | Listens to incoming sensor payloads and stores them in the database. |
| **`certificate_auto_gen`** | Admin Trigger | AWS IoT Core | Provisions IoT Things, creates certificates/keys, and packages credentials. |
| **`mail_service`** | Admin Trigger | AWS SES v2 | Dispatches custom template-based HTML emails with credentials attached. |
| **`cognito-custom-message`** | Cognito Trigger | Cognito User Pool | Replaces the default verification email with a branded ClimateNet email and verify link. |
| **`cognito-post-confirmation`** | Cognito Trigger | Django Backend | Notifies Django via webhook once a user confirms their email address. |

---

## 📖 Wiki Navigation & Guides

Explore the following pages for setup tutorials, reference guides, and configurations:

### ⚙️ Onboarding & Core Automations
* 🌡️ **[ClimateNet Data API](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/ClimateNet-Data-API)**
  * Setup guide for the `climate_net_api` Lambda behind the public `/getData` endpoint.
  * Covers the deployment package build, function configuration, environment variables, test events, and the API contract.
* 🔑 **[Certificate & Mail Automations](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Certificate-Automations)**
  * Detailed specifications for `certificate_auto_gen` and `mail_service` Lambdas.
  * Learn how dynamically requested DIY climate station certificates are generated, packaged into ZIP format, and emailed to users with custom HTML templates.
  * Covers payload formats, SES email templates, message threading, and secret configurations.
* 🔐 **[Cognito Authentication](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Cognito-Authentication)**
  * Specifications for the `cognito-custom-message` and `cognito-post-confirmation` Lambdas.
  * Explains the sign-up flow where Cognito handles email verification only, while Django remains the source of truth for accounts.
  * Covers trigger setup, environment variables, the webhook contract, and the shared-secret configuration.

### 🛠️ AWS Deployment Tutorials
* 📦 **[Creating AWS Lambda Functions](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-Lambda-function)**
  * A step-by-step guide to writing Python handlers locally, packaging dependencies into virtual environments, and uploading ZIP deployment packages to AWS Lambda.
* 🔗 **[Creating AWS API Gateway HTTP APIs](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-API-Gateway)**
  * How to set up an HTTP API in API Gateway, hook it up to a Lambda target, configure GET routes (`/getData`), and retrieve your deployment invocation URLs.

### 📁 Repository Structure Reference
* 📄 **[Home Page Documentation](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Home-Page-Documentation)**
  * Explains the directory layout and folder contents of the repository.

---

> [!NOTE]
> Most automated services use a local `config.py` module to store active keys and region targets. For templates and schemas, check out the **[Configuration & Secrets Management](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Certificate-Automations#3-configuration--secrets-management)** guide.
>
> Two exceptions read their configuration from **Lambda environment variables**, so credentials are never bundled into the deployment package: `climate_net_api` and the Cognito triggers.
