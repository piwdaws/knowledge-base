- For when a WAF/filter blocks requests containing SQL keywords (SELECT, UNION, etc.)
- Works on inputs taken as JSON/XML, not just query strings — injection isn't limited to the URL
- Weak filters only check for the literal keyword text, so encode/escape characters WITHIN the keyword
```xml
<stockCheck>
    <productId>123</productId>
    <storeId>999 &#x53;ELECT * FROM information_schema.tables</storeId>
</stockCheck>
```

- `&#x53;` is the XML escape for `S` — filter sees mangled text and lets it through, but the XML parser decodes it back to `SELECT` before it reaches the SQL interpreter
- Core idea applies beyond XML — any encoding layer that decodes AFTER the filter checks is a potential bypass (URL encoding, unicode, etc.)