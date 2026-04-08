# Discord Webhooks Integration

PW can send real-time notifications to your Discord server using Webhooks.

### How to set up:
1. Create a Webhook in your Discord Channel (Server Settings > Integrations).
2. Copy the Webhook URL.
3. Open `config.yml` and paste the URL:
```yaml
announcements:
  discord:
    enabled: true
    webhook-url: "YOUR_WEBHOOK_URL_HERE"
4. Run /pwreload in-game.
```
Events Sent:
Warp Creation (Green embed)
Warp Deletion (Red embed)
Teleport Notices (Blue embed)