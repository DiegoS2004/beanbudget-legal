# Bean Budget Legal Site

Static legal and support pages for the Bean Budget iOS app.

The policy reflects the app's current behavior:

- Manual financial entry with no bank connection
- On-device storage and private iCloud/CloudKit synchronization
- Local income confirmation notifications
- Siri and App Shortcuts
- No third-party advertising or cross-app tracking

Review the policy whenever those behaviors change. This template is not legal
advice.

## Deploy to Vercel

Install and authenticate the Vercel CLI, then deploy from this directory:

```sh
npx vercel
npx vercel --prod
```

Vercel will provide a production URL. Use these App Store Connect fields:

- Privacy Policy URL: `https://YOUR-DOMAIN/privacy`
- Support URL: `https://YOUR-DOMAIN/support`
- Marketing URL (optional): `https://YOUR-DOMAIN/`

You may attach a custom domain from the Vercel project settings.
