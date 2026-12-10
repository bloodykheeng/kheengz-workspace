# Inline rate limits share one counter

Found in Kheengz on 11 Dec 2026, in routes copied from GiftNest. GiftNest was not changed (workspace rule: bugs
found while copying are written down here, never fixed there).

## What is wrong

`giftnest-laravel/routes/api.php` has four inline limits with no name:

- line 44: `throttle:20,1` (sign-in and reset)
- line 53: `throttle:3,1` (resend an email code)
- line 99: `throttle:120,1`
- line 103: `throttle:240,1` (everything signed in)

Laravel's `ThrottleRequests::resolveRequestSignature()` keys an unnamed limit on the account, or on the IP when
signed out. It does not key on the route. So every inline limit with no name counts the same requests:

- Signed in, a route with a tighter limit inside the 240 group is refused (429) as soon as the person has made more
  requests than that limit in the minute, on any page. In Kheengz, a vendor who had browsed more than 10 requests
  could not send the debt prompt (`throttle:10,1`).
- Signed out, anything else from that IP counts against the sign-in's 20 and the resend's 3.

## The fix used in Kheengz

Give every inline limit its own counter with the third argument, the prefix:

```php
Route::middleware('throttle:20,1,auth')
Route::post('auth/email/resend', ...)->middleware('throttle:3,1,email-resend')
Route::middleware(['auth:sanctum', 'throttle:240,1,signed-in'])
```

A named limiter (`RateLimiter::for('name', ...)` with `throttle:name`) is keyed by its own name already and does not
have this problem.

## The test that keeps it fixed

`kheengz-laravel/tests/Feature/RateLimitsTest.php`:

1. A vendor makes 15 signed-in requests, then a debt prompt is answered by the shop, not with 429.
2. 25 storefront reads from one IP leave sign-in working.
3. 21 sign-in attempts are still stopped.
