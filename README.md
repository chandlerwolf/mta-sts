# mta-sts

The MTA-STS policy for chandlerwolf.co.uk, served by GitHub Pages at https://mta-sts.chandlerwolf.co.uk/.well-known/mta-sts.txt.

MTA-STS tells other mail servers how to deliver email to chandlerwolf.co.uk: only over an encrypted connection with a valid certificate, and only to the mail server the policy lists (Google Workspace: `smtp.google.com`). Mail servers learn that the policy exists from the `_mta-sts.chandlerwolf.co.uk` TXT record, then fetch it from the address above.

The policy is in `enforce` mode: mail servers that support MTA-STS refuse to deliver email to chandlerwolf.co.uk if they can't reach that mail server over a verified encrypted connection.

Mail servers that support TLS reporting send daily reports to tls-reports@chandlerwolf.co.uk, as set by the `_smtp._tls.chandlerwolf.co.uk` TXT record.

The site serves nothing but the policy, so https://mta-sts.chandlerwolf.co.uk/ shows a 404. That is expected.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push.
2. Change the `id` in the `_mta-sts.chandlerwolf.co.uk` TXT record. The ids are the date and a counter, such as `20260905T1`. Mail servers keep a copy of the policy for up to `max_age` seconds (now 604800, which is 7 days), and fetch a new one sooner only if the `id` changes.

Keep `CNAME`, which gives the site its address, and `.nojekyll`: without it, GitHub Pages leaves out the `.well-known` folder, since Jekyll skips folders whose names start with a dot.
