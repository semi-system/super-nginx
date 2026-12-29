# Security Policy

## Supported versions

Only the newest build of `ghcr.io/semi-system/super-nginx` gets fixes. Images are rebuilt every night, so please
pull `latest` again and check whether the problem is still there.

## Reporting a vulnerability

**Please do not open a public issue, discussion or pull request for a security problem.**

Report it privately through GitHub: repository → **Security** →
[**Report a vulnerability**](https://github.com/semi-system/super-nginx/security/advisories/new). Vietnamese and English are both welcome. Include:

- the image tag or, better, its digest;
- how to reproduce it, and what an attacker gains, from where;
- a proof of concept if you have one. Redact real keys, passwords and addresses.

What to expect:

- an acknowledgement within **7 days**;
- an assessment and, for a confirmed issue, a fix plan within **30 days**;
- a GitHub security advisory published together with the fix, crediting you unless you prefer otherwise.

## In scope

- getting past the login, or reading or changing data without it;
- reading certificate keys, password hashes, ACME accounts or backups;
- running code, or writing files outside `/data`, through a host, a certificate, a backup or any other input;
- a rendered configuration that opens more than what was set up, such as an access list that does not apply;
- a vulnerable component in the published image that has a fixed version we do not ship.

## Known limits

- Whoever signs in as admin controls nginx completely, custom snippets included. That is the purpose of the program.
- The admin interface on port 8181 is meant for a trusted network. Do not expose it to the internet.
- Whoever can read the `/data` volume can read the private keys in it.
