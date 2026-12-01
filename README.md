# Northbrook Demo Bank

A fictional, static demo site used as a software testing target. It follows the general layout conventions of a retail banking site but uses its own name, copy, and styling. It contains no third-party bank logos, branding, or copied text, and has no agent blocking logic.

- **Repository:** https://github.com/kevinjackey-katalon/Northbrook-Demo-Bank
- **Live site:** https://northbrook-demo-bank.vercel.app/
- **Requirements:** Jira project EB, release "Initial Release" (EB-1 to EB-10)

## Pages

- `index.html`: personal banking home page
- `register.html`: registration form placeholder (no data is stored)
- `styles.css`: styling
- `script.js`: account type tabs

## Sections (mapped to Jira requirements in project EB)

- Home loans (entry point and application link)
- Personal loan (online application)
- Northbrook Rewards (programme information)
- Online banking (web channel transactions)
- Digital wallets
- Account types (Basic, Current, Joint tabs)
- Register online call to action
- Sustainable cards
- Support (contact details, opening hours, immediate help)

## Deploying on Vercel

1. In Vercel, choose **Add New > Project** and import `kevinjackey-katalon/Northbrook-Demo-Bank`.
2. Framework preset: **Other**. No build command or output directory is needed.
3. Deploy. Vercel serves `index.html` at the root URL.

## Naming note

The repository, Vercel project, and public URL must not contain a real bank's brand name. An earlier deployment at `eurobanksitemirror.vercel.app` was flagged by Google Safe Browsing as a deceptive site, because a real bank's name in the hostname combined with retail banking content matches the phishing pattern that Safe Browsing screens for. Keep all names aligned with the fictional Northbrook brand.

## Notes

This is a fictional brand created for software testing. It is not a real financial institution.
