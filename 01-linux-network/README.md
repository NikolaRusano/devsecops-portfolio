# 01. Linux & Network Hardening (Nginx Reverse Proxy)

## Objective
Configure a hardened Nginx reverse proxy to hide server metadata, enforce browser security headers, and isolate internal application ports from direct external exposure.

## Security Controls Applied
- **Information Disclosure Prevention:** Disabled version broadcasting via `server_tokens off`.
- **Clickjacking & MIME-Sniffing Protection:** Enforced `X-Frame-Options "SAMEORIGIN"` and `X-Content-Type-Options "nosniff"` headers across all responses.
- **Network Isolation (Reverse Proxy):** Routed external port `80` traffic to internal loopback `127.0.0.1:8080` while forwarding `Host` and `X-Real-IP` headers.

## Verification
```text
\$ docker run --rm -v "\$(pwd)/nginx-hardened.conf:/etc/nginx/conf.d/default.conf:ro" nginx:alpine nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```
