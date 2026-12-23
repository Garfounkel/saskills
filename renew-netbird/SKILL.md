---
name: renew-netbird
description: Use when the user ask to renew or extend his NetBird VPN session.
---

# Renew NetBird

1. Read `daemonStatus`, `management.connected` and `sessionExpiresAt` from `netbird status --json`. For a status check, stop here. If disconnected or expired, report that extension requires an active tunnel. Never log out or restart the VPN.
2. Run `timeout 300 netbird login --extend --no-browser` once in a live process. Capture output privately and yield while it waits. Parse only the user-facing `user_code` from the HTTPS verification URL.
3. Immediately reply with a clickable link in the requesting private chat while the command runs. Substitute the URL-encoded code in `[NetBird device approval](<url>/oauth2/device?user_code=CODE)`. Include the code separately for manual entry fallback. Omit login hints, tokens and all other parameters. User completes SSO himself.
4. Wait for the same process, then recheck status. Confirm management is connected and expiry advanced. Report the new deadline in User's local time. If approval times out or expiry is unchanged, report that and stop without retrying.
