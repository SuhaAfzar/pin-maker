# Notes

This file is for notes only. It is excluded in _config.yml, so it is not published on the site.

Does your app store customer data? → No

The app has no server, no database and no storage (no localStorage, no cookies), and it makes no network requests of its own. Text goes straight into the user's design. Photos go to the user's own Canva account through Canva's upload API, so Canva stores them, not your app. That matches the "does not collect, store or share" line in your privacy policy, and the form and the policy should agree.

Security contact email → your dedicated app email

Use the same address you're putting on the privacy and terms pages, not your personal one. Pick one you'll actually check, because Canva will use it for security reports.

Does your app use AI? → No

Everything is fixed rules: pins come from title × photo combinations, colors are picked by pixel math and contrast checks, and boxes are found through the user's own connections. "Autofill" is Canva's data-connection feature, not AI.

![alt text](image.png)