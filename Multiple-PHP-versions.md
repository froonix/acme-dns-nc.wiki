Sometimes it's required to call the PHP interpreter explicitly:

```bash
php5 scripts/acme-dns-nc --delete "example.com"
php7.0 scripts/acme-dns-nc --delete "example.com"
```

Or change the [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)) of the executable.