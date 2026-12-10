# NV×ESPORT — Tournament Platform Starter

A mobile-friendly esports tournament website with player accounts, tournament listing, registrations, Razorpay order creation/payment-signature verification, player match area, and protected admin APIs.

## Requirements
- Node.js 20+
- A terminal/command line
- Razorpay account for live/test payments (optional until paid tournaments are enabled)

## Run locally
1. Extract this ZIP.
2. Open the project folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Set a long random `JWT_SECRET` (32+ characters), and change the admin email/password.
6. Run `npm start`.
7. Open `http://localhost:3000`.

Do not upload `.env` or share API secrets. The first admin is created on first startup if `ADMIN_EMAIL` and `ADMIN_PASSWORD` are set. If you change these after the admin already exists, the existing account is not overwritten.

## Razorpay setup
1. Create/verify your merchant account with Razorpay.
2. Copy Test Mode Key ID and Key Secret into `.env`.
3. Restart the server.
4. Test with Razorpay's official test payment methods.
5. Before accepting real money, complete merchant KYC/activation and replace test keys with live keys.
6. Never put `RAZORPAY_KEY_SECRET` in browser JavaScript. This project keeps it on the server and verifies the checkout signature.

A successful signature proves the checkout response matches the order, but for a production-money workflow also configure Razorpay webhooks (payment.captured/order.paid), verify webhook signatures against the raw request body, reconcile payment status server-side, and add refund/cancellation handling. Do not treat a client redirect alone as proof of payment.

## Admin API
Log in through `/api/auth/login` with the configured admin email/password, then send the returned token as `Authorization: Bearer TOKEN`.

- `GET /api/admin/overview`
- `GET /api/admin/registrations`
- `POST /api/admin/tournaments` JSON:
  `{"game":"BGMI","title":"Weekend Cup","mode":"Squad","entryFee":50,"prizePool":2000,"slots":64,"startsAt":"2027-02-01T18:00:00+05:30"}`
- `PATCH /api/admin/tournaments/:id` JSON:
  `{"status":"live","roomId":"123456","roomPassword":"abc123"}`

For quick manual API testing, use Postman or an API client. Admin management UI is not included yet; the admin endpoints are protected and ready for a dashboard to be added.

## Important before launch
- Replace `91XXXXXXXXXX` in `public/index.html` with your WhatsApp number (country code + number, digits only).
- Replace demo tournament data in `server.js` or manage it through the admin API.
- Add your terms, privacy policy, refund/cancellation policy, eligibility rules, fair-play/anti-cheat rules, and support details.
- Review local laws, game publisher tournament/community rules, tax/payment obligations, and age/parental-consent requirements before collecting entry fees.
- Deploy on a trusted Node.js host with HTTPS, persistent disk for `data/nv-esport.sqlite`, backups, and environment variables.
- This is a functional starter, not a fully audited production service. Add email verification, password reset, CSRF/origin controls, audit logs, webhook reconciliation, admin UI, monitoring, and security review before public launch.
