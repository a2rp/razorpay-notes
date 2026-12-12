# Chapter 8: Authentication, Headers, and API Permissions

## Authenticate from the backend

Razorpay APIs use authenticated requests. In the common HTTP Basic pattern, the key ID is the username and the key secret is the password. A maintained SDK can construct this header, reducing the chance of formatting mistakes. Authentication does not mean every request is permitted: account setup, product access, environment, and endpoint rules still matter.

A conceptual request looks like:

    Authorization: Basic base64(key_id:key_secret)
    Content-Type: application/json

Do not manually print or store the encoded header. Base64 is encoding, not encryption; anyone who sees the value can recover the credentials. Use TLS and trusted server-side code.

## Diagnose common failures

A 401 response usually points you to credentials or authentication configuration. A 403 can indicate an access or permission issue. A 400 often means the request does not match the endpoint contract. These are useful starting clues, not guaranteed explanations: inspect the response safely and follow the current API’s error details.

Check that the key belongs to the intended account and mode. Ensure there are no extra spaces, wrong environment variables, or secret values copied from another deployment.

## Exercises and answers

1. Does Base64 protect an API secret?
   Answer: No. It only encodes bytes; HTTPS and secret protection are still essential.

2. A test key is sent to a live endpoint. What should you check?
   Answer: Environment selection and the matching test/live key configuration.

## Challenge and answer

Challenge: A request succeeds locally but gets 401 in staging. List three safe checks.

Answer: Confirm staging variables are present and current; confirm key ID and secret belong together and match the target environment; inspect redacted request configuration and provider error details without logging the Authorization header.

## Key takeaway

Authenticate server-side, protect credentials, and troubleshoot mode and access separately from request validation.

## References

- [Razorpay API authentication](https://razorpay.com/docs/api/authentication/)
