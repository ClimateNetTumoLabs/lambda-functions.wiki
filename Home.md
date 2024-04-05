### Home Page Documentation for the `lambda-function` Repository

#### Overview
This repository is dedicated to AWS Lambda function examples, illustrating their creation, deployment, and integration with other AWS services. It consists of two primary directories: `climate_net_api` and `data_to_rds`, each tailored to distinct functionalities and integrations.

#### Repository Structure

- **`climate_net_api` Directory:**
  This directory hosts a Lambda function that retrieves data from AWS RDS and is integrated with AWS API Gateway. This setup allows the function to be triggered via HTTP requests.

- **`data_to_rds` Directory:**
  Here, you'll find a Lambda function that interacts with AWS IoT Core. This function is responsible for storing data received through MQTT messages in IoT Core.

#### Additional Resources
For detailed guides on AWS Lambda, including its creation and integration with AWS API Gateway, check the [Creating AWS Lambda function](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-Lambda-function) and [Creating AWS API Gateway](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-API-Gateway) sections of the wiki. These guides provide in-depth information to help you understand and leverage Lambda functions in conjunction with other AWS services.