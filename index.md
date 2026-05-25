# FaceReader — Privacy Policy

**Last updated: 25 May 2026**

FaceReader is a browser extension that describes the visible facial
expressions in photos you select on webpages you're already viewing. This
page explains what data the extension handles and what it does with it.

If you have questions, contact: **sir.almasi@gmail.com**

## What FaceReader collects

**On your device (browser local storage only):**
- A randomly generated anonymous install identifier (UUID). This identifier
  is created the first time you open the extension and is used by our
  backend only to track your remaining free-trial and purchased read
  balance. It cannot be used to identify you personally.
- Your extension settings (minimum image size, whether to show on-page
  pills, etc.).

**Sent to our backend when you click "Read selected":**
- The image bytes of each photo you have explicitly selected, resized to
  no more than 768 pixels on the long edge.
- Your anonymous install identifier (so we can decrement your remaining
  read balance).

**We do not collect or transmit:**
- Your name, email address, or any account information.
- Which webpages you visit or which pages you scan.
- Your browsing history, location, IP address (beyond what is necessary
  for an HTTPS request to reach our server), or any tracking identifier.
- Any data from images you did not explicitly select.

## How your selected images are used

When you select photos and click "Read selected", the extension sends
each photo to our backend (a Cloudflare Worker at
`mood-lens-api.sir-almasi.workers.dev`). The backend forwards the image
to **OpenAI's vision API** (model: `gpt-4o-mini`) along with a prompt
instructing the model to describe only the visible facial expression in
warm, accessible language.

The model returns a short text description (primary emotion, secondary
emotions, confidence, expression cues), which the extension shows you.

## Data retention

- **The extension's backend does not store your images.** Each image is
  forwarded to OpenAI in-memory and then discarded.
- **OpenAI's data handling** is governed by their API data usage policy,
  available at https://openai.com/policies/api-data-usage-policies . As
  of the date above, OpenAI does not use API inputs to train their
  models and retains API request data only as needed for abuse
  monitoring, typically up to 30 days.
- Your install identifier and credit balance are stored on our backend
  (Cloudflare KV) only for as long as needed to honor your purchased
  reads. There is no expiry policy; if you reinstall the extension a new
  identifier is generated and the old one becomes orphaned.

## Payments

Top-ups (£3 for 100 reads) are processed by **Stripe**. Stripe receives
the payment details you enter on their hosted checkout page; we never
see or store your card data. Stripe's privacy policy is at
https://stripe.com/privacy . The only payment information we receive is
a webhook event from Stripe confirming the payment succeeded, which we
use to credit your install identifier with 100 reads.

## What FaceReader explicitly does NOT do

- Does not judge attractiveness, beauty, or appearance.
- Does not infer age, weight, race, gender identity, or any protected
  attribute.
- Does not claim to know what the person in the photo actually feels —
  only what is visible in their expression.
- Does not track which webpages you visit or scan.
- Does not show advertising.

## Your rights

Because we collect no personally identifying information, we have no
account or data tied to you that we could delete on request. If you
want to abandon your install identifier, simply uninstall and reinstall
the extension — a new identifier will be generated on first run.

## Changes to this policy

If we update this policy, we will change the "Last updated" date at the
top. Material changes will also be noted in the extension's release
notes.

## Contact

For privacy questions or concerns: **sir.almasi@gmail.com**
