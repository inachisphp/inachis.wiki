# System Configuration
Before you can start using inachis, you must create your first administrator from the terminal. This can be done using:

```bash
php bin/console create:admin
```

You will then be able to visit the admin interface, and sign in.

<img width="605" height="582" alt="image" src="https://github.com/user-attachments/assets/49070e69-75ce-4f08-8148-a63d469a137d" />


# Security Configuration
The `security.json` configuration file can be used to configure different security headers to be sent to browsers such as Content Security Policy.

    {
        "encryptionKey": "your-key-goes-here",
        "csp": {
            "enforce": {
            },
            "report": {
            }
        }
    }

# Route Configuration
Coming soon...