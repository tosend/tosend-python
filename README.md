# toSend Python SDK

Official Python SDK for [toSend](https://tosend.com), a transactional email service for apps, websites and agencies.

[![PyPI version](https://badge.fury.io/py/tosend.svg)](https://badge.fury.io/py/tosend)
[![Python Versions](https://img.shields.io/pypi/pyversions/tosend.svg)](https://pypi.org/project/tosend/)

## What is toSend?

toSend is a transactional email service, in the same category as Postmark, Mailgun, SendGrid and Resend. It delivers the email your app sends, such as password resets, receipts and notifications. It also sends marketing email, such as newsletters, to people who opted in. You can send through the REST API, an SMTP relay, or the free FluentSMTP plugin on WordPress. toSend is built by WPManageNinja, the team behind FluentSMTP, FluentCRM and Fluent Forms.

- One plan with every feature included: verified domains, 14-day searchable logs, automatic suppressions and signed webhooks
- A workspace for each project or client, with its own domains, API keys and sending reputation (the API calls a workspace a team)
- Official SDKs for [Node.js](https://github.com/tosend/tosend-node), [Python](https://github.com/tosend/tosend-python), [Go](https://github.com/tosend/tosend-go), [PHP](https://github.com/tosend/tosend-php) and [Laravel](https://github.com/tosend/tosend-laravel)
- A hosted [MCP server](https://tosend.com/docs/guide/mcp/) to manage your account from Claude, ChatGPT or any MCP client
- Data [stored in the EU](https://tosend.com/eu/)

To send email you need an API key from the [dashboard](https://dash.tosend.com) and a verified sending domain.

[Website](https://tosend.com) · [Docs](https://tosend.com/docs/) · [API reference](https://tosend.com/docs/api/introduction/) · [Pricing](https://tosend.com/pricing/)

## Features

- Send one email, or up to 100 in one batch request
- To, CC and BCC with up to 50 recipients per email, plus reply-to and custom headers
- File attachments and inline images, up to 10 MB per email
- A plain-text version is generated for you when you send only HTML
- Account info: status, credit balance, send rate and the verification status of each domain
- An Admin API client (`ToSendAdmin`) for agencies and platforms: create a workspace for each client, add domains and read their DNS records, create sending keys, manage webhooks and suppressions, and read email logs
- `ToSendError` with the API's message and field errors, and `is_validation_error`, `is_authentication_error` and `is_rate_limit_error` checks
- No dependencies: the SDK uses only the standard library. Type hints are included (`py.typed`)
- Python 3.8 or higher

## Installation

```bash
pip install tosend
```

## Examples

See the [examples](examples) folder for complete working examples:

- [Send Email](examples/send_email.py) - Send a single email
- [Batch Send](examples/batch_send.py) - Send multiple emails in one request
- [Account Info](examples/account_info.py) - Get account information and domains

```bash
export TOSEND_API_KEY=tsend_your_api_key
python examples/send_email.py
```

## Quick Start

```python
from tosend import ToSend

client = ToSend("tsend_your_api_key")

response = client.send(
    from_address={"email": "hello@yourdomain.com", "name": "Your App"},
    to=[{"email": "user@example.com"}],
    subject="Welcome!",
    html="<h1>Hello!</h1><p>Thanks for signing up.</p>",
)

print(response.message_id)
```

## Usage

### Send an Email

```python
response = client.send(
    from_address={"email": "hello@yourdomain.com", "name": "Your App"},
    to=[
        {"email": "user@example.com"},
        {"email": "another@example.com", "name": "John Doe"},
    ],
    subject="Hello!",
    html="<h1>Welcome</h1>",
    text="Welcome",  # optional
)
```

### With CC, BCC, and Reply-To

```python
response = client.send(
    from_address={"email": "hello@yourdomain.com"},
    to=[{"email": "user@example.com"}],
    cc=[{"email": "cc@example.com"}],
    bcc=[{"email": "bcc@example.com"}],
    reply_to={"email": "support@yourdomain.com", "name": "Support"},
    subject="Hello",
    html="<p>Hello World</p>",
)
```

### With Attachments

```python
import base64

with open("invoice.pdf", "rb") as f:
    content = base64.b64encode(f.read()).decode()

response = client.send(
    from_address={"email": "hello@yourdomain.com"},
    to=[{"email": "user@example.com"}],
    subject="Your Invoice",
    html="<p>Please find your invoice attached.</p>",
    attachments=[
        {
            "type": "application/pdf",
            "name": "invoice.pdf",
            "content": content,
        }
    ],
)
```

### Inline Images

Give an attachment a `content_id` and reference it from the HTML with `cid:`:

```python
with open("logo.png", "rb") as f:
    logo = base64.b64encode(f.read()).decode()

response = client.send(
    from_address={"email": "hello@yourdomain.com"},
    to=[{"email": "user@example.com"}],
    subject="Welcome",
    html='<img src="cid:logo@yourdomain.com" alt="Logo">',
    attachments=[
        {
            "type": "image/png",
            "name": "logo.png",
            "content": logo,
            "content_id": "logo@yourdomain.com",
        }
    ],
)
```

### Batch Sending

Send multiple emails in a single request:

```python
response = client.batch([
    {
        "from": {"email": "hello@yourdomain.com"},
        "to": [{"email": "user1@example.com"}],
        "subject": "Hello User 1",
        "html": "<p>Welcome!</p>",
    },
    {
        "from": {"email": "hello@yourdomain.com"},
        "to": [{"email": "user2@example.com"}],
        "subject": "Hello User 2",
        "html": "<p>Welcome!</p>",
    },
])

for result in response.results:
    if result.status == "success":
        print(f"Sent: {result.message_id}")
    else:
        print(f"Failed: {result.message}")
```

### Get Account Info

```python
info = client.get_account_info()

print(info.account.status)            # "active"
print(info.account.credit_balance)    # None means the account does not consume credits
print(info.account.limit_per_second)

for domain in info.domains:
    print(f"{domain.domain_name}: {domain.verification_status}")
```

## Admin API

`ToSendAdmin` is a separate client for the [Admin API](https://tosend.com/docs/api/admin-api). It takes an admin key (`tsend_admin_...`) and refuses a sending key at construction. Each call needs the matching [scope](https://tosend.com/docs/api/admin-api#scopes) on the key; a missing one raises `ToSendError` with status 403 and `error.code == "insufficient_scope"`.

```python
import os
from tosend import ToSendAdmin

admin = ToSendAdmin(os.environ["TOSEND_ADMIN_KEY"])

# Act on one of your client teams (sends X-Account-Id)
client = admin.for_account(4203)

domain = client.create_domain("client.example.com")
detail = client.get_domain(domain["id"])
print(detail["dns_records"]["dkim"])  # show these records to your client

# Needs api_keys:write and emails:send
key = client.create_sending_key("Client: Acme Corp")
print(key["api_key"])  # returned once, store it now

# Needs emails:send
client.send(
    from_address={"email": "hello@client.example.com"},
    to=[{"email": "user@example.com"}],
    subject="Hi",
    html="<p>Hello</p>",
)
```

Also available: `get_info`, `list_domains`, `delete_domain`, `list_emails`, `get_email`, `list_suppressions`, `delete_suppression`, `list_webhooks`, `create_webhook`, `update_webhook`, `delete_webhook`, `list_sending_keys`, `delete_sending_key`, `list_teams`, `create_team` (`create_team("Acme", ses_region="eu-central-1")` for an EU team; the region can't be changed later), `update_team` and `batch`. List methods take `page` and `per_page` and return a dict with `data`, `total`, `page` and `per_page`; single-resource methods return the resource as a dict.

## Configuration

### With Options

```python
client = ToSend(
    api_key="tsend_your_api_key",
    base_url="https://api.tosend.com",  # optional
    timeout=60,  # optional, in seconds
)
```

## Error Handling

```python
from tosend import ToSend, ToSendError

client = ToSend("tsend_your_api_key")

try:
    response = client.send(
        from_address={"email": "hello@yourdomain.com"},
        to=[{"email": "user@example.com"}],
        subject="Hello",
        html="<p>Hello</p>",
    )
except ToSendError as e:
    print(f"Error: {e.message}")
    print(f"Status: {e.status_code}")
    print(f"Type: {e.error_type}")
    print(f"Details: {e.errors}")

    if e.is_validation_error:
        # Handle validation error (422)
        pass

    if e.is_authentication_error:
        # Handle auth error (401/403)
        pass

    if e.is_rate_limit_error:
        # Handle rate limit (429)
        pass
```

## Type Hints

The SDK includes full type hints. You can also use the provided dataclasses:

```python
from tosend import ToSend, Address, SendEmailRequest

client = ToSend("tsend_your_api_key")

# Using Address dataclass
from_addr = Address(email="hello@yourdomain.com", name="Your App")
to_addr = Address(email="user@example.com")

response = client.send(
    from_address=from_addr,
    to=[to_addr],
    subject="Hello!",
    html="<h1>Welcome!</h1>",
)
```

## MCP server

toSend has a hosted [MCP](https://modelcontextprotocol.io) server, so an AI assistant or coding agent can work with a toSend account directly. It can add a domain and list the DNS records that are missing, create a sending key, look up whether an email was delivered, and list bounces and suppressions. There is nothing to install.

| Setting | Value |
|---|---|
| Server URL | `https://mcp.tosend.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You approve the connection in the toSend dashboard and choose the workspace and permissions |

Claude Code:

```bash
claude mcp add --transport http tosend https://mcp.tosend.com/mcp
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "tosend": { "url": "https://mcp.tosend.com/mcp" }
  }
}
```

Claude, ChatGPT and VS Code are covered in the [MCP guide](https://tosend.com/docs/guide/mcp/). The server is listed in the official [MCP Registry](https://registry.modelcontextprotocol.io) as `com.tosend/tosend`, and the [tosend-mcp repository](https://github.com/tosend/tosend-mcp) has the full tool list.

## API limits and behaviour

| | |
|---|---|
| Base URL | `https://api.tosend.com` |
| Sending key | Starts with `tsend_`. Create it in the [dashboard](https://dash.tosend.com/app/api-keys). It can be restricted to one sending domain |
| Admin key | Starts with `tsend_admin_`. Used only by the Admin API client |
| From address | Must use a domain you have verified in toSend |
| Recipients | Up to 50 per email across `to`, `cc` and `bcc` |
| Attachments | Up to 10 MB per email in total |
| Batch | Up to 100 emails per request |
| Rate limit | The API returns `429` with a `Retry-After` header. Wait that long, then send the same request again |
| SMTP | `smtp.tosend.com` on port 465 (SSL/TLS) or 587 (STARTTLS), if you prefer SMTP to the API |

Full details are in the [API reference](https://tosend.com/docs/api/introduction/).

## Requirements

- Python 3.8 or higher
- No external dependencies (uses only standard library)

## License

MIT
