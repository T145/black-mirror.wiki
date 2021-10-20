# Source Format
```json
"unique_key_name": {
  "_desc": "string",
  "_notes": "string",
  "_homepage": "string",
  "list": "black|white",
  "content": "tar|7z|zip|gz|text",
  "filters": {
    "raw|adblock|unique_filter_id|etc": "domain|ipv4|ipv6"
  },
  "checksums": {
    "sha256|md5|etc": "<hash>"
  },
  "mirrors": "string[]",
  "variants": "string[]",
  "scan": "boolean"
}
```

# Functionality
When an aria2 download completes, leverage the download-complete [web hook](https://aria2.github.io/manual/en/html/aria2c.html#event-hook) to immediately process the file, effectively making most file operations parallel. Order does not matter since everything is sorted at the end.

# Utils
Restrict utility usage to `mawk` and `miller` as much as possible.

Use a short Nim program leveraging [`nimarchive`](https://github.com/genotrance/nimarchive) to quickly handle all archives.