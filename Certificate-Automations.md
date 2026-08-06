# ClimateNet AWS Lambda Services Wiki

This documentation covers the two serverless Lambda functions that power the automated provisioning, certificate distribution, and communication workflows for ClimateNet DIY weather stations:
1. **Certificate Automation Lambda (`certificate_auto_gen`)**: Registers IoT Things on AWS, generates security credentials, and packages device configurations.
2. **Mail Service Lambda (`mail_service`)**: Handles event-based email communication via AWS SES v2 with HTML templates and attachments.

---

## 1. Certificate Automation for AWS IoT

The `certificate_auto_gen` Lambda automates the creation, management, and deletion of AWS IoT certificates and Things. It allows Django to provision new hardware devices dynamically and securely packages credentials for the device.

### Features
* **Certificate & Key Generation**: Generates private keys, public keys, device certificates, and downloads the Amazon Root CA.
* **Dynamic IoT Provisioning**: Checks for existing IoT Things, creates them under the `WeatherStationDevices` type if missing, and attaches the active certificate.
* **Security Policies**: Attaches the `WeatherStationDevicePolicy` policy to the generated certificates.
* **Structured Configuration Packaging**: Compiles all credentials and config into a ZIP file formatted directly for deployment on the weather station.
* **Device De-provisioning**: Handles clean deletion of Things and their associated certificates (including detaching, deactivating, and deleting them from AWS IoT).

### API Specification
All requests are sent via **POST** with a JSON body.

#### Create Device & Credentials
Triggered when registering or approving a new weather station.
* **Request Payload**:
  ```json
  {
      "thingName": "Device123456"
  }
  ```
> [!NOTE]
> The Lambda automatically extracts the numeric suffix from the `thingName` (e.g., `Device123456` → `123456`) to define the device ID.
* **Successful Response**:
  A base64-encoded ZIP file with `Content-Type: application/zip` and `Content-Disposition: attachment; filename="Device123456_credentials.zip"`.
* **ZIP Archive Internal Structure**:
  ```text
  ├── certificates/
  │   ├── certificate.pem.crt    # Device certificate
  │   ├── private.pem.key        # Private key
  │   ├── public.pem.key         # Public key
  │   └── rootCA.pem             # Amazon Root CA 1
  └── .env                       # Environment configuration file
  ```
* **`.env` File Contents**:
  ```ini
  DEVICE_ID=123456
  MQTT_TOPIC=climatenet/device/123456/data
  MQTT_BROKER_ENDPOINT=your-mqtt-endpoint.iot.us-east-1.amazonaws.com

  #Custom database names must include the .json extension, for example: local_data.json
  LOCAL_DB=
  ```

#### Delete Device & Credentials
Triggered when terminating a station.
* **Request Payload**:
  ```json
  {
      "thingName": "Device123456",
      "delete": true
  }
  ```
* **Successful Response**:
  ```json
  {
      "status": "success",
      "message": "Deleted Thing: Device123456",
      "param": "Device123456"
  }
  ```

---

## 2. Event-Based Mail Service

The `mail_service` Lambda orchestrates user communications by sending structured HTML notifications using AWS SES v2. It is typically triggered by Django administrative actions.

### Features
* **Shared Base Layout**: Fetches a standard layout template (`base.html`) and inserts specific template content dynamically.
* **CDN-Hosted Templates**: Fetches templates remotely (e.g., S3 static hosting) to allow styling updates without redeploying the Lambda code.
* **Warm-Start Memory Cache**: Caches fetched HTML templates in-memory to minimize S3 fetch latency across repeated invocations.
* **Asset Cache Busting**: Appends timestamp-based query parameters to static asset links (e.g., banners) dynamically to prevent email clients from serving stale images.
* **Standalone Conversation Threading**: Injects a unique `Message-ID` and matching `References` header to force strict email clients (like Gmail) to treat each notification as a standalone email instead of grouping them.
* **Base64 Attachments**: Decodes and attaches binary payloads (such as the generated credentials ZIP) on the fly.

### API Specification
All requests are sent via **POST** with a JSON body.

#### Request Payload
```json
{
    "event": "approval",
    "recipient": "user@example.com",
    "name": "John Doe",
    "access_uuid": "a7b8c9d0-1234-5678-abcd-ef0123456789",
    "attachment": "UEsDBAoAAAAAA...",
    "attachment_filename": "Device123456_credentials.zip"
}
```

#### Field Details
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `event` | String | Yes | Type of notification (`notify`, `approval`, `rejection`, `termination`, `password_reset`). |
| `recipient` | String | Yes | Recipient email address. |
| `name` | String | No | Recipient full name (for template personalization). |
| `access_uuid` | String | No | Unique access request UUID used to construct links. |
| `reset_link` | String | No | Full password-reset URL, including its `#uid=…&token=…` fragment. Used by `password_reset`. |
| `attachment` | String | No | Base64-encoded string of the file to attach. |
| `attachment_filename` | String | No | Filename of the attachment (defaults to `attachment.zip`). |

#### Supported Events & Mappings
| Event Code | Email Subject | Remote HTML Template |
| :--- | :--- | :--- |
| `notify` | Thanks for Your Request – ClimateNet DIY Kit | `notify.html` |
| `approval` | Your ClimateNet DIY Kit Has Been Approved! | `approval.html` |
| `rejection` | Update on Your ClimateNet DIY Kit Request | `decline.html` |
| `termination` | ClimateNet Device Termination Notice | `termination.html` |
| `password_reset` | Reset your ClimateNet password | `reset_password.html` |

An unrecognised `event` is rejected outright (`Unknown event '<x>'`) and no mail
is sent, so a new email type always means adding an entry to `TEMPLATES` in
`lambda_function.py`.

#### Template Variables

Every template is rendered with `recipient_name`, `recipient_email` and
`cache_buster`. Any other key in the request body reaches the Lambda but is
forwarded into the template **only if it is listed in
`PASSTHROUGH_VARIABLES`** — currently `access_uuid` and `reset_link`. The
allow-list is deliberate: passing the whole body through would let a caller
inject arbitrary markup by naming a key after a placeholder in `base.html`.

> [!WARNING]
> A variable a template uses but the Lambda does not forward fails silently —
> the `{{placeholder}}` survives into the delivered email, which looks correct
> apart from a dead link. Add the key to `PASSTHROUGH_VARIABLES` alongside any
> template that needs it.

> [!NOTE]
> All templates are hosted on: `https://climatenet.am/statics/mail/`
>
> They are fetched at runtime rather than bundled with the Lambda, so a new
> template must be uploaded there before its event works — otherwise the call
> fails with `Template file not found`. Since `_TEMPLATE_CACHE` survives warm
> invocations, a replaced template can take a cold start to show up.

---

## 3. Configuration & Secrets Management

Both Lambdas utilize a centralized `config.py` module to configure runtime variables and AWS client sessions. Create a `config.py` in each service directory based on `config_template.py`:

### Certificate Automation Config (`certificate_auto_gen/config_template.py`)
```python
ACCESS_KEY = "AWS_ACCESS_KEY_ID"
SECRET_KEY = "AWS_SECRET_ACCESS_KEY"
REGION = "us-east-1"

MQTT_ENDPOINT = "your-mqtt-endpoint.iot.us-east-1.amazonaws.com"
MQTT_TOPIC = "climatenet/device" # base topic path
```

### Mail Service Config (`mail_service/config_template.py`)
```python
ACCESS_KEY = "AWS_ACCESS_KEY_ID"
SECRET_KEY = "AWS_SECRET_ACCESS_KEY"
REGION = "us-east-1"
SENDER = "ClimateNet <noreply@climatenet.am>"
```
