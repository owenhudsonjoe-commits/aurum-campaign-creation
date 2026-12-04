## What will change

- Replace the existing Summer Sale campaign with a winter-themed banner design and “Winter Sale Is On” wording on the home and sale pages.
- Update the saved store banner and seasonal homepage label so the winter campaign appears across devices.
- Add an empty Jackets collection to the storefront filters and `/admin` collection list.
- Replace the checkout QR with the QR image you uploaded.
- Make checkout OCR read receipt screenshots and accept a name match for “IMTIYAZAN SAIM”; then show “Order submitted successfully.”

## Payment clarity

OCR can recognize text in a screenshot, but it cannot prove that money reached the account. The success message will say the order was submitted for payment review, not that payment was confirmed.

## Technical details

- Keep product records, prices, discounts, and existing product categories unchanged. The catalog currently has no separate Summer product category, so only the seasonal campaign wording will change.
- Generate one winter couture campaign image and use it in the new banner design.
- Use browser-based OCR, with a small test for matching the exact recipient name.
- Update the saved shared catalog banner, homepage label, and collection list; use the uploaded QR through the project asset flow.
- Require a name-matched receipt screenshot before submitting either payment method; retain the existing checkout form and cart behavior.

## Not included

- No changes to product information, prices, navigation structure, or payment provider integration.
- No claim of automated bank/payment verification or completed payment.