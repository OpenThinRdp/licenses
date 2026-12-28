# OpenThinRDP licences

The signed list of the licences in force for the paid modules of the OpenThinRDP Manager, served at
https://openthinrdp.com/licenses/active.txt.

- Only random serial numbers: no names, no sites, no contact details.
- Signed twice, with OpenPGP (Ed25519) and with ML-DSA: `active.txt.sig` and `active.txt.mldsa`. The public keys
  ship with the Manager and with OpenThinRDP, which refuse a list whose signatures do not check out.
- Signed again every day, also when nothing changed. A list counts for 45 days from the day it was signed, so an
  old copy stops counting on its own.

A licence is in force while its serial is in the list: revoking it, or reaching its last day, takes it out.
