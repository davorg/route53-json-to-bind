i# route53-json-to-bind

A small, deliberately boring shell script that converts **AWS Route 53 DNS records** into a **BIND-style zone file** suitable for import into other DNS providers (most notably Cloudflare).

It exists because AWS does not provide a native “export zone file” option, and because DNS migrations should be *auditable, repeatable, and scriptable*.

---

## What it does

* Accepts **either**:

  * a Route 53 **hosted zone ID**, or
  * a **JSON file** previously exported from Route 53
* Emits a **BIND-compatible zone file** to `stdout`
* Normalises record values so external hostnames are always **absolute** (adds trailing dots where needed)
* Optionally:

  * excludes or includes `SOA` and `NS` records
  * warns about AWS‑specific **ALIAS** records without trying to guess how to convert them

The output is intentionally “records only” — no `$ORIGIN`, no `$TTL` directives — which is exactly what Cloudflare’s importer expects.

---

## Requirements

* POSIX shell (`sh`)
* [`jq`](https://stedolan.github.io/jq/)
* [`aws`](https://docs.aws.amazon.com/cli/) CLI (only required when using a hosted zone ID)

---

## Usage

```bash
route53-json-to-bind [options] <hosted-zone-id | records.json> > zonefile
```

### Options

| Option             | Description                                                        |
| ------------------ | ------------------------------------------------------------------ |
| `--include-soa-ns` | Include `SOA` and `NS` records in the output (default: omit)       |
| `--warn-alias`     | Detect and warn about Route 53 ALIAS records (written to `stderr`) |
| `-h`, `--help`     | Show usage                                                         |

---

## Examples

### Export directly from Route 53

```bash
route53-json-to-bind Z1234567890ABC > example.com.zone
```

### Process an existing JSON export

```bash
route53-json-to-bind route53-records.json > example.com.zone
```

### Warn about ALIAS records during export

```bash
route53-json-to-bind --warn-alias Z1234567890ABC > example.com.zone
```

Example warning output (to `stderr`):

```text
⚠️  WARNING: 2 Route 53 ALIAS record(s) detected:
  - example.com. → d1234abcdef.cloudfront.net.
  - images.example.com. → mybucket.s3-website-eu-west-1.amazonaws.com.
    These are AWS-specific and must be recreated manually in Cloudflare.
```

---

## What it does *not* do

* It does **not** attempt to convert Route 53 **ALIAS** records.
* It does **not** emit Route 53 nameservers or SOA records unless explicitly asked.
* It does **not** try to guess provider-specific replacements.

This is by design. Silent “helpfulness” during DNS migrations is how outages happen.

---

## Notes on Cloudflare

Cloudflare’s zone-file importer:

* accepts standard BIND syntax
* ignores `SOA` and `NS` records if present
* requires external hostnames to be **absolute**

This script emits output that matches those expectations.

---

## License

MIT — do what you like, just don’t blame the script if you ignore the warnings and break mail.

---

## Philosophy

DNS is foundational infrastructure.

Tools that touch it should be:

* readable
* predictable
* auditable
* boring

This one is.

