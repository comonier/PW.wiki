# Discord Webhooks Integration

PW can send real-time notifications to your Discord server using Webhooks.

### How to set up:
1. Create a Webhook in your Discord Channel (**Server Settings > Integrations**).
2. Copy the **Webhook URL**.
3. Open `config.yml` and paste the URL in the `announcements.discord.webhook-url` field.
4. Set `enabled: true`.
5. Run `/pwreload` in-game.

### Events Logged:
* **Warp Creation:** Notifies when a new warp is public.
* **Warp Deletion:** Logs when a warp is removed.
* **Teleportation:** Tracks player movement through warps.
