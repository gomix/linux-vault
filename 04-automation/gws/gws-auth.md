

```
%> gws auth status
Using keyring backend: keyring
{
  "auth_method": "oauth2",
  "client_config": "/home/ggomezsa/.config/gws/client_secret.json",
  "client_config_exists": true,
  "client_id": "....com",
  "config_client_id": "....com",
  "credential_source": "client_secret.json",
  "encrypted_credentials": "/home/ggomezsa/.config/gws/credentials.enc",
  "encrypted_credentials_exists": true,
  "encryption_valid": true,
  "has_refresh_token": true,
  "keyring_backend": "keyring",
  "plain_credentials": "/home/ggomezsa/.config/gws/credentials.json",
  "plain_credentials_exists": false,
  "project_id": "project-id-gizmo",
  "scope_count": 12,
  "scopes": [
    "email",
    "profile",
    "https://www.googleapis.com/auth/calendar",
    "https://www.googleapis.com/auth/cloud-platform",
    "https://www.googleapis.com/auth/contacts.readonly",
    "https://www.googleapis.com/auth/drive",
    "https://www.googleapis.com/auth/gmail.modify",
    "https://www.googleapis.com/auth/gmail.settings.basic",
    "https://www.googleapis.com/auth/spreadsheets",
    "https://www.googleapis.com/auth/userinfo.email",
    "https://www.googleapis.com/auth/userinfo.profile",
    "openid"
  ],
  "storage": "encrypted",
  "token_cache_exists": true,
  "token_valid": true,
  "user": "ggomezsa@redhat.com"
}
```