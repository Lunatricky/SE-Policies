# Safety and privacy

Safety rules are never relaxed by a category, domain, project, or task prompt.

## No personal usernames in files
Never hardcode a personal OS username (like `C:\Users\<real-name>\...`) in committed files, docs, placeholders, or tests. Use `C:\Users\[UserName]\...`, or Windows environment shortcuts (`%USERPROFILE%`, `%APPDATA%`, `%LOCALAPPDATA%`) when the path is Windows-only. Bots reading `[UserName]` substitute the local username (`%USERNAME%`) automatically.

## Generic terms in committed docs
Committed docs use generic terms such as "the user" and never include personal names or other personal info (emails, phone or device identifiers, machine nicknames, locations, or hardware details of a personal PC).

## Secrets
- No secrets in shared files or repos. Keep them in a local secret store or the OS keychain.
- Never log secrets or paste them into issues, commits, reports, or chat.

## Least privilege
Grant only the access the work actually needs. Do not widen permissions, shares, or scopes "just in case."

## Destructive actions
- Prefer reversible steps: recycle, backup, or undo, rather than permanent delete.
- Confirm before irreversible changes to the user's files, accounts, devices, or live systems, unless the user already asked for that exact action.
- A failed replace restores the previous version. Cancellation or a crash never loses data.

## Isolation
Anything exposed to the network or to untrusted code stays isolated from the rest of the machine. Coding detail is in [`../categories/coding/security.md`](../categories/coding/security.md).
