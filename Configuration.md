# System Requirements

- PHP 8.3
- ImageMagick with libheif (Optional: for HEIC -> JPEG conversions)

# System Configuration
## Optional: Installing ImageMagick with libheif
The following example is based on Ubuntu, but can be adapter to other Linux distros.


## Create you first admininstrator
Before you can start using inachis, you must create your first administrator from the terminal. This can be done using:

```bash
php bin/console create:admin
```

You will then be able to visit the admin interface, and sign in.

<img width="605" height="582" alt="image" src="https://github.com/user-attachments/assets/49070e69-75ce-4f08-8148-a63d469a137d" />

### Showing Warnings when Hot-linked Images are used

You should not hot-link to images on other people's sites, and to deter this, you can enable badges in the post list to warn you if you've mistakenly done so. A future improvement for this will be to white-list CDNs.

To enabled this, in your `.env.local` add:

```yaml
WARN_HOTLINKED_IMAGES_ENABLED=1
```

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