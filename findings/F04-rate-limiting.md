# F04: Rate limiting and daily usage caps

![Severity](https://img.shields.io/badge/Severity-Low%2FInfo-FFC233?style=flat-square) ![Status](https://img.shields.io/badge/Status-Passed-2EA8E6?style=flat-square)

**Category:** OWASP API4:2023 Unrestricted Resource Consumption

## Configuration

```js
const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 250,
  message: { error: 'Too many requests from this IP, please try again after 25 seconds.' }
});

app.use('/api', apiLimiter);
```

The limit is 250 requests per IP per 15 minutes, shared by all `/api/*` routes. A separate per-user daily chat cap comes from `Plan.dailyMessages` (10) and `ChatUsage`, and is checked before any model call.

## Test 1: daily chat cap
Remaining messages counted down 2, 1, 0. The next request returned 429: "The tutor is resting for today. Come back tomorrow."

![Chat cap](../assets/screenshots/rate-limit-chat.png)

## Test 2: global IP limiter
260 requests to `/api/auth/google` returned `{ '302': 236, '429': 24 }`. About 14 earlier requests in the same window had used part of the 250 quota.

![OAuth limiter](../assets/screenshots/rate-limit-oauth.png)

## Issue found
The error message says to retry after 25 seconds, but the window is 15 minutes.

## Future hardening
Planned improvements for future releases.

- Change the message to say 15 minutes.
- Add a stricter limiter (about 20 requests per 15 minutes) on `/api/auth/google`.
- For classrooms behind one NAT address, key limits on signed-in users by `req.userId`, after `requireAuth`. The global IP limiter would also need adjusting, since it would still be shared.
- Use a Redis store (`rate-limit-redis`) if the backend runs on more than one instance.
