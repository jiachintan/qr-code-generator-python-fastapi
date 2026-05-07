# QR Code Generator Prototype

## System Requirements

Build a dynamic QR code system where:
- Users submit a long URL and get back a short URL token + QR code image
- The QR code encodes a short URL that redirects (302) to the original URL via your server
- Users can modify the target URL after QR code creation
- Users can delete a QR code (soft delete)
- Users can optionally set an expiration timestamp on create or update
- Deleted or expired links return appropriate HTTP status codes
- URL validation: format check, normalization, malicious URL blocking

## Design Questions

Answer these before you start coding:

1. **Static vs Dynamic QR Code:** Why does this system use dynamic QR codes (encode short URL) instead of static (encode original URL directly)? When would you choose static instead?

Dynamic QR codes store a short URL instead of the original URL, allowing the destination to be updated later, analytics tracking, expiration, and soft delete support. Static QR codes directly encode the original URL and are better when the link never changes and no backend is needed.

2. **Token Generation:** How will you generate short URL tokens? What happens when two different URLs produce the same token? How does collision probability change as the number of tokens grows?

Short tokens can be generated using Base62 encoding of a unique database ID or random strings. If two URLs generate the same token (collision), the system must regenerate a new token and enforce a UNIQUE constraint in the database. Collision probability increases as more tokens are created and the token space becomes fuller.

3. **Redirect Strategy:** Why 302 (temporary) instead of 301 (permanent)? What are the trade-offs for analytics, URL modification, and latency?

302 redirects are used because the destination URL may change later and analytics require every scan to hit the server. 301 redirects are heavily cached by browsers, making URL updates and tracking less reliable, though they can reduce latency.

4. **URL Normalization:** What normalization rules do you need? Why is `http://Example.com/` and `https://example.com` potentially the same URL?

Normalization ensures logically identical URLs are treated the same by lowercasing domains, removing default ports/trailing slashes, sorting query parameters, and filtering tracking parameters. http://Example.com/ and https://example.com may reach the same site because many servers automatically redirect HTTP to HTTPS.

5. **Error Semantics:** What should happen when someone scans a deleted link vs a non-existent link? Should the HTTP status codes be different?

A non-existent token should return 404 Not Found, while a deleted or expired token should return 410 Gone because it previously existed but is no longer available. Different status codes help with debugging, analytics, and user understanding.

## Verification

Your prototype should pass all of these:

```bash
# Create a QR code - passed
curl -X POST http://localhost:8000/api/qr/create \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}'
# → 200, returns {"token": "...", "short_url": "...", "qr_code_url": "...", "original_url": "..."}

# Redirect - passed

curl -o /dev/null -w "%{http_code}" http://localhost:8000/r/{token}

curl -o /dev/null -w "%{http_code}" http://localhost:8000/r/vArqGqh 

# → 302

# Get info - passed
curl http://localhost:8000/api/qr/{token}

curl http://localhost:8000/api/qr/vArqGqh
# → 200, returns token metadata

# Update target URL - passed
curl -X PATCH http://localhost:8000/api/qr/{token} \
  -H "Content-Type: application/json" \
  -d '{"url": "https://new-url.com"}'

curl -X PATCH http://localhost:8000/api/qr/vArqGqh \
  -H "Content-Type: application/json" \
  -d '{"url": "https://new-url.com"}'
# → 200

# Redirect now goes to new URL
curl -o /dev/null -w "%{redirect_url}" http://localhost:8000/r/{token}
curl -o /dev/null -w "%{redirect_url}" http://localhost:8000/r/vArqGqh
# → https://new-url.com

# Delete - passed
curl -X DELETE http://localhost:8000/api/qr/{token}
curl -X DELETE http://localhost:8000/api/qr/vArqGqh
# → 200

# Redirect after delete - passed
curl -o /dev/null -w "%{http_code}" http://localhost:8000/r/{token}

curl -o /dev/null -w "%{http_code}" http://localhost:8000/r/vArqGqh

# → 410 Gone - The resource existed before, but has been permanently removed.

# Non-existent token
curl -o /dev/null -w "%{http_code}" http://localhost:8000/r/INVALID
# → 404 - The server cannot find the requested resource.

# QR code image - passed
# (create a new one first, then)
curl -o /dev/null -w "%{http_code} %{content_type}" http://localhost:8000/api/qr/{token}/image

# Create a QR code 
curl -o /dev/null -w "%{http_code} %{content_type}" http://localhost:8000/api/qr/MqMJi85/image
# → 200 image/png

# Analytics
curl http://localhost:8000/api/qr/{token}/analytics

curl http://localhost:8000/api/qr/MqMJi85/analytics
# → 200, returns {"token": "...", "total_scans": N, "scans_by_day": [...]}
```

## Suggested Tech Stack

Python + FastAPI recommended, but you may use any language/framework.
