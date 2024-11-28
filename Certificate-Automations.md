# Certificate Automation for AWS IoT

## Overview
This Lambda function automates the process of creating, managing, and deleting AWS IoT certificates and attaching them to Things. It is designed for provisioning IoT devices dynamically with proper authentication and secure communication.

---

## Features
1. **Certificate Creation**  
   - Generates private and public keys along with a certificate.
   - Retrieves the CA certificate for the created certificate.

2. **Thing Management**  
   - Dynamically creates and names IoT Things.
   - Attaches certificates to Things if not already attached.
   - Deletes Things and their associated certificates.

3. **Policy Management**  
   - Supports attaching IoT policies to Things for secure communication.

4. **Export Credentials**  
   - Provides a downloadable ZIP file containing:
     - Device certificate (`certificate.pem.crt`)
     - Private key (`private.pem.key`)
     - Public key (`public.pem.key`)
     - Root CA (`rootCA.pem`)
     - Device ID (`deviceID.txt`)

5. **Error Handling**  
   - Comprehensive error responses for debugging and fault tolerance.

---

## Usage

### Endpoints
1. **GET /create**  
   Creates a new Thing and certificate, then returns a ZIP file with credentials.
   
   - **Input (JSON):**
     ```json
     {
       "thingName": "Device1"
     }
     ```
   - **Response:**  
     Base64-encoded ZIP file containing credentials.

2. **POST /delete**  
   Deletes an existing Thing and its associated certificates.  
   - **Input (JSON):**
     ```json
     {
       "thingName": "Device1",
       "delete": true
     }
     ```
   - **Response:**  
     Confirmation of deletion.

---

## Workflow
1. **Create a Thing:**
   - Generates a unique Thing name (`Device{n}` where `n` is the next available number).
   - Creates and attaches a certificate and keys.

2. **Attach Policy (Optional):**
   - Attaches a pre-defined policy (`WeatherStationDevicePolicy`) to the certificate for permissions.

3. **Export Credentials:**
   - Packages all required files into a ZIP for device configuration.

4. **Delete a Thing:**
   - Deactivates and deletes the associated certificate.
   - Deletes the Thing.

---

## Files and Functions

### `lambda_function.py`
- **`lambda_handler(event, context)`**: Main entry point for the Lambda function.
  - Creates and deletes Things.
  - Generates credentials and returns them in a ZIP file.

### `certificate.py`
- Functions for interacting with AWS IoT:
  - `create_keys_and_certificate()`
  - `check_or_create_thing(thing_name)`
  - `attach_certificate_to_thing(thing_name, certificate_arn)`
  - `delete_thing_certificate(thing_name)`
  - `list_things()` and `list_thing_principals(thing_name)`

### `response_handler.py`
- Utility functions to handle responses:
  - `build_response()`
  - `build_simple_response()`
  - `build_error_response()`

---

## Prerequisites
1. AWS IoT setup with proper IAM permissions.
2. Configure Lambda's environment with AWS access and secret keys.

---

## Example Deployment
1. Deploy the Lambda function.
2. Trigger using API Gateway or directly via the AWS Console.

---


