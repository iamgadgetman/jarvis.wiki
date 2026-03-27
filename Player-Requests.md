# Player Requests

The player request system lets players ask Jarvis for items or assistance in natural language. Jarvis queues the request and an admin approves or denies it — players can't just ask for diamonds and get them instantly.

---

## How It Works

1. A player asks Jarvis for something:
   ```
   jarvis, can I have some iron armor?
   jarvis, I need food
   ```
2. Jarvis acknowledges the request and tells the player it's pending admin approval
3. Admins are notified in-game of the pending request
4. An admin reviews and approves or denies it

---

## Admin Commands

```
/jarvis requests           — List all pending requests with IDs
/jarvis approve <id>       — Approve and fulfill the request
/jarvis deny <id>          — Deny the request (player is notified)
```

Example:

```
/jarvis requests
> [1] Steve: "can I have some iron armor?" (2 minutes ago)
> [2] Alex: "I need 10 steak" (just now)

/jarvis approve 1
> Jarvis: Request #1 approved. Giving Steve iron armor.

/jarvis deny 2
> Jarvis: Request #2 denied.
```

---

## Permissions

- Submitting requests: `jarvis.use` (all players by default)
- Managing requests: `jarvis.admin` (ops by default)

---

## Notes

- Requests are queued in memory and do not persist through server restarts
- Approving a request triggers Jarvis to give the player the requested items via the normal confirmation system
- Admins can view the request list at any time; there is no notification expiry
- The AI parses the player's request and determines what items to give — review each request before approving
