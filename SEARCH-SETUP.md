# Website maintenance and search setup checklist

## Search Console (account owner action)

1. Sign in to Google Search Console using the Google account that manages the firm.
2. Add `https://singhassociates.github.io/` as a URL-prefix property and complete the ownership verification method Google provides. No verification token can be safely invented or added without access to the account.
3. Submit `https://singhassociates.github.io/sitemap.xml` under **Sitemaps**.
4. Use **URL inspection** for the homepage, appointment page and each service page; request indexing after checking the live URL.
5. Review indexing, Core Web Vitals and enhancements periodically. Search indexing and ranking are not guaranteed.

## Google Business Profile (business owner action)

- Claim or create the profile for Singh & Singh Associates. Use the real business name, accurate address/service area, phone number and working hours; do not add unverified hours, credentials, reviews or categories.
- Choose only categories that accurately describe the actual services. Keep the name/address/phone consistent with the website.
- Add genuine office and team photographs only with permission. Invite real clients to leave honest reviews; do not buy, fabricate or gate reviews.
- Verify the profile using Google's current verification process. The repository does not establish whether a profile already exists or who owns it.

## Before launch / ongoing

- Verify FormSubmit email activation and send a test enquiry from desktop and mobile. The front-end honeypot is a basic spam deterrent, not server-side abuse prevention.
- Verify all displayed fees, professional history and service scope with the firm before publication. Starting fees are not a guarantee of total charges.
- Test navigation, links, keyboard-only use, contrast, language strings and form failure states on phone and desktop.
- Use PageSpeed Insights and the Rich Results Test after deployment; review their findings rather than assuming structured data guarantees a search feature.
- GitHub Pages is a static host. Do not place API secrets in client-side files. For stronger spam/rate controls, use a backend form provider with server-side spam controls.
- No analytics tags or consent cookies are included in the refreshed pages. If analytics is added later, update the privacy notice and implement an appropriate consent flow first.
