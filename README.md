# PlaceMeNet Matrimonial

Static frontend for `https://matrimonial.placemenet.com`. Serve `public/`; there is no build step.

## ARSYS deployment

1. Set the subdomain's document root to `public/` in your checkout, or upload the contents of `public/` into the document root assigned to `matrimonial.placemenet.com`.
2. Verify that DNS for `matrimonial.placemenet.com` points to the assigned ARSYS host. Enable TLS for that hostname and test HTTPS before enabling the HTTP redirect.
3. In the existing Supabase project, open Authentication → URL Configuration and add `https://matrimonial.placemenet.com/` to Redirect URLs. Keep `https://placemenet.net/` allowed while the existing site is in service.
4. On the ARSYS hostname, test registration with a test email, confirm that the email opens the ARSYS hostname, then test sign-in and resending the verification email.

This frontend uses the existing Supabase Auth project. Profile persistence, photo upload, matchmaking, interest requests, messaging, payments and administration are demonstration flows and require a backend before a public service launch. Avoid using real member information when testing those flows.
