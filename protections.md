# Protection Integration

PW automatically detects and hooks into the following plugins to ensure players only create warps where they have build/trust permissions:

*   **WorldGuard:** Checks for the `BUILD` flag in regions.
*   **GriefPrevention:** Validates if the player is an owner or has trust in the claim.
*   **RedProtect:** Checks region leadership or member build rights.

### 🛡️ Safety Checks
The system also validates the ground before teleporting or setting a warp:
*   **Blocked Blocks:** Lava, Water, Air, Fences, Glass Panes, Crops.
*   **Auto-Lock:** If a claim is deleted or the location becomes unsafe, the warp is automatically locked to prevent deaths.
