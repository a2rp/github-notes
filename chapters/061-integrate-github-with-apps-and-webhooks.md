# Integrate GitHub with Apps and Webhooks

## Goals

Understand GitHub Apps, webhook events, signature verification, safe retries, and how to avoid building integrations around long-lived personal credentials.

## Apps and webhooks

A GitHub App is an integration identity that can be installed on selected accounts or repositories and granted specific permissions. This makes it possible to request only the access the integration needs. A personal access token represents a user and is often a poor fit for a long-running shared service.

A webhook sends an HTTP request to your service when an event occurs, such as a pull request opening or a release being published. Webhooks reduce repeated polling, but your server must be reachable and must validate every request.

## Handle webhooks safely

A robust webhook receiver should:

1. Accept requests only over HTTPS.
2. Read the raw request body and verify GitHub's signature using the configured webhook secret.
3. Reject invalid signatures before processing the payload.
4. Check the event type and action, then validate required fields.
5. Return a quick success response and process longer tasks asynchronously.
6. Record the delivery ID so retries do not perform the same operation twice.
7. Avoid logging secrets or unnecessary personal data.

The signature check must use the exact raw body that was signed. Parsing and re-serializing JSON before verification can change bytes and break validation. Use a maintained library and follow the official validation guide rather than inventing cryptographic code.

## Build an idempotent handler

Webhook deliveries may be retried or arrive more than once. An idempotent handler checks the delivery identifier or event state before creating duplicate comments, deployments, or tickets. Acknowledge events you do not handle without treating them as failures. For temporary downstream errors, use a queue and controlled retries.

Do not assume events arrive in the order you expect. Before applying a state change, read the current object or compare timestamps and identifiers where needed. Limit which events are subscribed to so the integration receives only what it needs.

## Exercises

1. Why is a GitHub App often better than one person's token for a team integration?
2. Why verify the webhook signature before trusting the payload?
3. What does idempotent processing protect against?
4. Why should the handler return quickly and queue slower work?

## Challenge

Design a webhook integration that creates a chat notification when a pull request is opened. Include the app permissions, event subscription, request verification, duplicate-delivery handling, and data you would avoid logging.

### Sample answer

Install an app only on the needed repository with read access to pull requests and subscribe to pull request events. The HTTPS receiver verifies the signature over the raw body, handles only the opened action, records the delivery ID, and queues a notification. Logs include delivery status and request ID but not the webhook secret or complete user payload.

## Answers

1. The app can have its own identity, scoped installation, and permissions independent of a team member's account.
2. The signature confirms that the body came from a holder of the webhook secret and was not changed in transit.
3. It prevents duplicate side effects when GitHub retries a delivery or the same event is processed twice.
4. A quick response avoids timeouts; a queue lets the integration retry downstream work in a controlled way.

## Further reading

- [GitHub Docs: About GitHub Apps](https://docs.github.com/en/apps/overview)
- [GitHub Docs: Webhooks](https://docs.github.com/en/webhooks)
- [GitHub Docs: Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
