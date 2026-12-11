# Veda Ventures service counter

A prototype for an e-Sevai service counter in The Nilgiris. One self-contained page, no build step, no server, no paid service. It runs entirely in the phone's browser.

## What it does

Picks a service from the ones the centre actually files. Records the citizen's consent, taken by signature on a separate bilingual slip in Tamil and English. Reads the UIDAI secure QR on the citizen's Aadhaar, on the device, and discards the image. Drafts the form field by field, with every field confirmed by the operator before it moves on. Leaves the government's own form format untouched. Holds a filled form on the device when the biometric or OTP fails, so nothing is typed twice. Times each request from walk-in to walk-out.

## What it does not do

It files nothing and sends nothing. It is a prototype. It does not read anything out of a photograph; only the signed QR is read. It does not verify the UIDAI signature on the QR, which is production work.

## Running it

Open index.html. Nothing to install.

## Licence

MIT. See LICENSE.
