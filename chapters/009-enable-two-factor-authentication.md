# Enable Two-Factor Authentication

## Goals

Understand how two-factor authentication (2FA) works, choose a primary method, and prepare a recovery plan.

## What 2FA adds

A password proves one thing you know. A second factor proves something else you have or are. When 2FA is enabled, signing in requires both the password and a code, approval, security key, or passkey, depending on the method you configure.

Use the strongest method available to you and register more than one recovery option where possible. Common options include an authenticator app that creates time-based codes, a passkey, or a physical security key. Save the one-time recovery codes in a password manager or another safe offline location. Do not put them in a repository.

Example recovery plan:
- Primary: authenticator app on your phone.
- Backup: passkey on a second trusted device.
- Emergency: downloaded recovery codes stored securely.

A recovery code is for regaining access, not for routine sign-in. Used codes cannot be reused; generating a new set invalidates the old set. Test your method without logging out of all devices.

## Exercises

1. What two things does 2FA require?
2. Why should you keep recovery codes outside GitHub?
3. What happens to a recovery code after use?

## Challenge

Write down your primary method and two backup options. Store the actual secrets privately, not in this exercise or any repository.

## Answers

1. Your password and a second authentication factor.
2. Anyone with access to the repository could use them to take over the account.
3. It is single-use and cannot be reused.

## Further reading

[GitHub Docs: Securing your account with 2FA](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa)
[GitHub Docs: 2FA recovery methods](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication-recovery-methods)
