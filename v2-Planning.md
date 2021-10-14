# Source Format
```json
"unique_key_name": {
  "_desc": "string",
  "_notes": "string",
  "_homepage": "string",
  "list": "black|white",
  "content": "tar|7z|zip|gz|text",
  "filters": [
    { "raw|adblock|unique_filter_id|etc": "domain|ipv4|ipv6" }
  ],
  "mirrors": "string[]",
  "variants": "string[]",
  "scan": "boolean"
}
```