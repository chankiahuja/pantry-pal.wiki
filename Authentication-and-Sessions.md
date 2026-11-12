# Authentication and Sessions

PantryPal uses one-time codes sent by email. Passwords are not part of the current sign-in flow.

## Sign-up and sign-in

```mermaid
flowchart TD
    Open["Open login or signup"] --> Session["Read session + CSRF token"]
    Session --> Existing{"Already signed in?"}
    Existing -->|Yes| Dashboard["Open Dashboard"]
    Existing -->|No| Details["Enter email; name is also required for signup"]
    Details --> Request["Request one-time code"]
    Request --> Mail["SMTP sends six-digit code"]
    Mail --> Verify["Submit code"]
    Verify --> Valid{"Current, unused and unexpired?"}
    Valid -->|No| Retry["Show generic error or rate limit"]
    Valid -->|Yes| Rotate["Create/reuse account and rotate session ID"]
    Rotate --> Dashboard
```

Important behaviour:

- Codes expire after five minutes by default and can be used once.
- Request, resend and verification limits are enforced by the server.
- Login does not reveal whether an email has an account.
- Signup requires a name and may create the account only after successful verification.
- The browser demo code is never accepted by the real backend.

## Sessions

- Authentication is stored through Spring Session JDBC.
- `PANTRYPAL_SESSION` is HttpOnly and SameSite=Lax. It is Secure outside the local profile.
- Signed-in sessions survive page refreshes and backend restarts when the database remains available.
- A valid session can be restored without asking for another OTP.
- Logout invalidates the server session, clears cached account data and returns the browser to public access.
- Unsafe API requests require the current CSRF token.

If the session endpoint is temporarily unavailable—for example while free staging wakes up—the UI fails closed and offers **Retry connection**. It does not assume the user is logged out or erase the session cookie. A successful retry can restore the same valid session without another OTP.

## Protected and public routes

Public routes include the landing page, login, signup, contact and privacy notice. Dashboard, Inventory, Shopping Lists, Account and protected API routes require a real session in full-stack mode.

The local `dev:mock` preview is separate. Its access gate and browser data do not create a Spring session and must not be described as real authentication.

For the full request sequence and failure table, see [EMAIL-OTP-AUTH-FLOW.md](https://github.com/chankiahuja/pantry-pal/blob/GS-134/docs/EMAIL-OTP-AUTH-FLOW.md).

