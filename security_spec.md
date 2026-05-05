# Security Specification - Seven Poker Club

## 1. Data Invariants
- A player must have a phone number to exist.
- A player's balance cannot be negative.
- If a balance is 0, the player is marked as eliminated and cannot join new rounds.
- A round must belong to a valid room.
- Only the current player in a round can perform betting actions (`bet`, `call`, `fold`, `all-in`).
- Admin fields (`isAdmin`) can only be modified by existing admins.

## 2. The "Dirty Dozen" Payloads (Attacks to block)
1. **Balance Spoofing**: Player attempts to set their balance to $999,999 on creation.
2. **Identity Theft**: Player A tries to update Player B's displayName.
3. **Ghost Bet**: Player A tries to place a bet when it's Player B's turn.
4. **Illegal Join**: Eliminated player tries to join an active round.
5. **Negative Bet**: Player tries to "bet" a negative amount to gain money.
6. **Double Spend**: Player tries to bet more than their current balance.
7. **Admin Escalation**: Player tries to set `isAdmin: true` on their own profile.
8. **Shadow Field**: Player tries to add a `isVerified: true` field to bypass checks.
9. **History Tampering**: Player tries to delete a transaction record.
10. **State Skipping**: Player tries to set room status to `SHOWDOWN` while players are still betting.
11. **Orphaned Round**: Player tries to create a round for a non-existent room.
12. **PII Leak**: Non-admin user tries to list all phone numbers of other players.

## 3. Test Runner (Logic Outline)
We will verify that:
- `create` on `/users/{id}` succeeds only for the authenticated UID and enforces starting balance.
- `update` on `/users/{id}` for `balance` is only allowed as part of a round outcome or admin adjust.
- `update` on `/rooms/{id}/rounds/{id}` restricts `playerStates` updates to the active player's sub-keys.
- `list` on `/users` is restricted to PII (phone) only for admins or the owner.
