# ClimateNet Cognito Authentication Lambdas

Two Lambda functions support ClimateNet's sign-up flow. Both are **Cognito
trigger** functions — they are invoked by the User Pool itself, not through API
Gateway.

1. **`cognito-custom-message`**: replaces Cognito's plain verification email with a branded ClimateNet email containing a click-to-verify link.
2. **`cognito-post-confirmation`**: notifies the Django backend after a user confirms their email.

---

## How Sign-Up Works

Cognito is used for **email verification only**. Django stays the single source
of truth for user accounts and passwords — Cognito never receives a real
password, only a random throwaway one.

```text
User submits signup form
   │
   ▼
Django  ── caches the registration, calls Cognito SignUp
   │
   ▼
Cognito ── fires "Custom Message" trigger
   │          └─► cognito-custom-message  →  branded email with verify link
   ▼
User clicks the link
   │
   ▼
Django  ── confirms the code with Cognito, creates the real account
   │
   ▼
Cognito ── fires "Post Confirmation" trigger
              └─► cognito-post-confirmation  →  POST to Django webhook
```

> [!NOTE]
> The post-confirmation webhook is a **safety net**. Normally Django has already
> created the account when the user clicked the link; the webhook covers the case
> where the user confirms but never lands back on the site.

---

## 1. Custom Message Lambda (`cognito-custom-message`)

Builds the verification email. Cognito would otherwise send a bare numeric code
with no branding.

### Trigger
Cognito User Pool → **Custom message**

Handles `CustomMessage_SignUp`, `CustomMessage_ResendCode`, and
`CustomMessage_ForgotPassword`. Any other trigger source passes through
untouched.

> [!NOTE]
> The `CustomMessage_ForgotPassword` branch is currently unreachable. Password
> resets are owned by Django — it issues its own token and sends the email
> through `mail_service` (`password_reset` event), never calling Cognito's
> `ForgotPassword`. This is deliberate: the pool is wiped periodically, so an
> account may have no entry in it. The branch is left in place in case that
> ever changes, but it is not the live path.

### Environment Variables
| Variable | Example | Purpose |
|----------|---------|---------|
| `REDIRECT_URL` | `https://climatenet.am/verify` | Base URL of the frontend verification page |

### The Verification Link

```text
https://climatenet.am/verify#code=123456&username=user%40example.com
```

Two deliberate details:

* **The code sits in the URL fragment (`#`), not a query string (`?`).** Fragments are never sent to a server, so the code stays out of access logs and off cross-origin `Referer` headers.
* **`username` is the email address, not `event["userName"]`.** This pool uses email as an alias attribute, so Cognito's `userName` is an internal UUID that Django can't match. Cognito accepts the email alias for `ConfirmSignUp` just as well.

The email itself is inline-styled HTML matching the `mail_service` branding
(banner, green CTA button, ClimateNet signature), with a plain-text fallback
link for clients that block buttons.

---

## 2. Post Confirmation Lambda (`cognito-post-confirmation`)

Tells Django that a user finished verifying.

### Trigger
Cognito User Pool → **Post confirmation**

Handles `PostConfirmation_ConfirmSignUp` only; other sources pass through.

### Environment Variables
| Variable | Example | Purpose |
|----------|---------|---------|
| `DJANGO_WEBHOOK_URL` | `https://climatenet.am/api/webhooks/cognito-confirm/` | Django webhook endpoint |
| `WEBHOOK_SHARED_SECRET` | *(random string)* | Must match `WEBHOOK_SHARED_SECRET` in Django's `.env` |

### Request Sent to Django

```http
POST /api/webhooks/cognito-confirm/
Content-Type: application/json
X-Webhook-Secret: <WEBHOOK_SHARED_SECRET>
```
```json
{
    "sub": "9f3a2b1c-...",
    "username": "9f3a2b1c-...",
    "email": "user@example.com"
}
```

Django authenticates the call with the shared secret (the Lambda has no session
or CSRF token) and prefers `email` over `username`, since `username` carries
Cognito's internal UUID.

> [!IMPORTANT]
> `WEBHOOK_SHARED_SECRET` must be **identical** in the Lambda's environment
> variables and in Django's `.env`. If they differ, Django rejects the webhook
> with `403` and the safety net silently stops working.

### Failure Behaviour
The Lambda catches and logs every exception rather than raising. A Lambda error
would make Cognito fail the confirmation, locking the user out of an account
they just verified — so a webhook failure must never surface to the user.

Both Lambdas use only the Python standard library (`urllib`), so there are no
dependencies to package.

---

## Deployment Notes

1. Create each function (see [Creating AWS Lambda Function](https://github.com/ClimateNetTumoLabs/lambda-functions/wiki/Creating-AWS-Lambda-function)).
2. Set the environment variables above.
3. Attach the triggers in **Cognito → User Pool → User pool properties → Lambda triggers**:
   * *Custom message* → `cognito-custom-message`
   * *Post confirmation* → `cognito-post-confirmation`
4. No API Gateway is needed — Cognito invokes both directly.

### Related IAM Permission
Deleting a ClimateNet account also removes the user from the Cognito pool.
That runs from Django (not a Lambda) and requires the `climatenet-backend`
IAM user to hold:

```json
{
    "Effect": "Allow",
    "Action": "cognito-idp:AdminDeleteUser",
    "Resource": "arn:aws:cognito-idp:us-east-1:<account-id>:userpool/<pool-id>"
}
```
