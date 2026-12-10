# Review Account Settings and Sessions

## Goals

Find important account controls and periodically check which devices and applications can access your GitHub account.

## Settings worth knowing

Account settings include profile details, email addresses, password and authentication options, sessions, SSH keys, personal access tokens, applications, billing, and notification preferences. The available menu labels can change, but settings pages are grouped by purpose.

Review sessions and sign out devices you no longer recognize or use. Review authorized applications and remove access that is unnecessary. Keep SSH keys and tokens limited to the machine or workflow that needs them. A token should have only the required permissions and an expiration appropriate to its use.

Example review:
1. Open account Settings.
2. Check active sessions and authorized applications.
3. Remove an old laptop or app you no longer use.
4. Confirm two-factor authentication and recovery methods still work.

Do not paste token values into an issue, README, screenshot, or terminal transcript that may be shared. If a credential leaks, revoke it immediately and replace it.

## Exercises

1. What should you do with an unfamiliar active session?
2. Why remove an application you no longer use?
3. What is the first action if a token is exposed?

## Challenge

Create a monthly account-security checklist with four checks and a reminder date.

## Answers

1. Sign it out, then change your password if you suspect unauthorized access.
2. It reduces unnecessary access to your account.
3. Revoke the exposed credential immediately, then review activity and create a replacement if needed.

## Further reading

[GitHub Docs: Account and profile settings](https://docs.github.com/en/account-and-profile)
