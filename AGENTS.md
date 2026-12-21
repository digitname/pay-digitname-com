# AGENTS.md — digitname/pay-digitname-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-digitname-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/digitname.com/pay-digitname-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
