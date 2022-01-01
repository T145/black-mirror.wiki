# Source Format
```json
"unique_key_name": {
  "_desc": "string",
  "_notes": "string",
  "_homepage": "string",
  "method": "block|allow",
  "content": {
    "filter": "designation",
    "type": "tarball|gzip|7z|zip|text"
  },
  "formats": [
    {
      "filter": "designation",
      "format": "subdomain|domain|ipv4|ipv4_cidr|ipv6"
    }
  ],
  "checksums": {
    "sha256|md5|etc": "<hash>"
  },
  "mirrors": "string[]",
  "variants": {
    "pihole": "URL"
  },
  "scan": "boolean"
}
```

- `subdomain` is a new format that will output to the `domain` list but will include subdomains.
  - `domain` will only output a domain name and TLD and not subdomains (i.e. `example.com` and not `www.example.com`).

# Function
Use `grepip` to get IPv4s and IPv6s, `grepcidr` to whitelist CIDR ranges and IPs, and `grep -Po '.*?//\K.*?(?=/)'` to match domains.