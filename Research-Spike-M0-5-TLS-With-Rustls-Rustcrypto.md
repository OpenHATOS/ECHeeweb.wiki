# Research: Spike M0.5, TLS with rustls-rustcrypto

- **Status:** research
- **Date:** 2026-12-10
- **Related:** [Plan-Headless-MVP](Plan-Headless-MVP) (task M0.5), [ADR-0002](ADR-0002-Pure-Rust-Policy-And-Native-Code-Register), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform), [Research-Spike-M0-1-Engine-Parts-On-Musl](Research-Spike-M0-1-Engine-Parts-On-Musl)

This page gives the result of spike M0.5. The spike connects with TLS to the top 100 domains of the Tranco list. It uses `rustls` with the pure-Rust `rustls-rustcrypto` provider. The page also gives a decision about the provider risk.

## 1. Result

- The provider made no TLS failure. Each failure also occurs with curl and OpenSSL on the same host.
- 68 domains completed a TLS handshake and returned an HTTP status. 64 used TLS 1.3, and 4 used TLS 1.2.
- 4 domains failed the certificate check: one expired certificate and three wrong names. The check is correct for each one.
- 28 domains had no web server: 22 have no address, and 6 did not accept a connection. Most are CDN, DNS or other infrastructure names.
- Two problems are not in the provider: the `webpki-roots` license failed `cargo deny` (now in the allowlist), and `native-check` reports `ring`, which is not in the build. Section 6 gives the details.

## 2. Decision about the provider risk

The README of `rustls-rustcrypto` says: "USE THIS AT YOUR OWN RISK! DO NOT USE THIS IN PRODUCTION". It gives two reasons: the cipher suite list is not complete, and the RustCrypto crates have no formal verification and no FIPS certificate.

Decision for the MVP:

- Use `rustls-rustcrypto` `=0.1.0-pre.0` as the only provider. AGENTS.md requires this provider, and HATOS uses the same version in `hatos-syslog`, `hatos-otel`, `hatosctl` and `hatos-imager-core`.
- The cipher suite gap has no effect on the top 100. The provider has the suites that the servers selected.
- Write the provider risk in the release notes of v0.1.0 (task M5.7). The text says that the TLS code has no formal verification, no FIPS certificate and no independent audit.
- Keep the provider behind the `CryptoProvider` of `rustls`. A change to another pure-Rust provider is then a change in one place.
- Look at this decision again when `rustls-rustcrypto` makes a stable release, or when a security advisory affects it.

## 3. Method

1. Get the Tranco list `382KL` of 2026-12-09, top 100 domains, from `https://tranco-list.eu/download/382KL/100`.
2. Add one crate to the spike workspace. It depends on `rustls` 0.23.48 with the features `std`, `tls12` and `logging` only, on `rustls-rustcrypto` `=0.1.0-pre.0`, and on `webpki-roots` 1.0.12.
3. For each domain, find the address and connect to port 443 with a time-out of 8 seconds. If this fails, try the name with `www.` in front.
4. Do the TLS handshake. Use the Mozilla root store from `webpki-roots`, and send ALPN `http/1.1`.
5. Send `HEAD /` and read the status line.
6. Record the TLS version, the cipher suite, the key exchange group and the status line. For a failure, record the error.
7. Do the same request with curl and OpenSSL for each TLS failure and for each connection failure.
8. Build in release mode for `x86_64-unknown-linux-musl`. Run with 16 threads.

The spike does not test HTTP/2, client certificates or session resumption.

## 4. Measurements

| Item | Value |
|---|---|
| Time for 100 domains, 16 threads, with the time-outs | 17.4 s |
| Binary size, release, not stripped | 3.1 MB |
| Packages in the normal dependency tree for the musl target | 102 |
| Native code in the build | None (see section 6) |

### Provider

| Item | Value |
|---|---|
| TLS 1.3 cipher suites | `AES_128_GCM_SHA256`, `AES_256_GCM_SHA384`, `CHACHA20_POLY1305_SHA256` |
| TLS 1.2 cipher suites | `ECDHE_ECDSA` and `ECDHE_RSA` with `AES_128_GCM_SHA256`, `AES_256_GCM_SHA384` and `CHACHA20_POLY1305_SHA256` |
| Key exchange groups | `X25519`, `secp256r1`, `secp384r1` |
| Not in the provider | Post-quantum hybrid groups (for example `X25519MLKEM768`), `secp521r1`, CBC suites, RSA key exchange |

### Selected by the 68 servers

| Item | Count |
|---|---|
| TLS 1.3 | 64 |
| TLS 1.2 | 4 |
| `TLS13_AES_128_GCM_SHA256` | 51 |
| `TLS13_AES_256_GCM_SHA384` | 13 |
| `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | 2 |
| `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | 1 |
| `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` | 1 |
| Group `X25519` | 61 |
| Group `secp384r1` | 4 |
| Group `secp256r1` | 3 |

## 5. Failures

| Domain | Result | Fact | Same result with curl and OpenSSL |
|---|---|---|---|
| `ezviz7.com` (as `www.ezviz7.com`) | TLS | The certificate expired in November 2020. | Yes, "certificate has expired" |
| `googlevideo.com` | TLS | The certificate is only for `www.google.com`. | Yes, "no alternative certificate subject name matches" |
| `windows.net` | TLS | The certificate is only for `reroute443.microsoft.com`. | Yes |
| `edgekey.net` (as `www.edgekey.net`) | TLS | The certificate is only for `test.edgekey.net`. | Yes |
| `mail.ru`, `dzen.ru`, `baidu.com`, `qq.com` | Connect | Time-out. Port 80 also has a time-out. | Yes. The network of the host blocks these addresses. |
| `domaincontrol.com` | Connect | Connection refused. | Yes |
| `lsrelayaccess.com` | Connect | Time-out. | Curl: connection reset. No TLS server. |
| 22 other domains | DNS | No address for the name or for the `www` name. | Not tested. These are infrastructure names. |

## 6. Findings

1. **No provider failure.** Each server that has a valid certificate completed the handshake.
2. **No post-quantum key exchange.** Chrome and Firefox offer `X25519MLKEM768`. The provider does not have it, so the servers selected `X25519`. This is a gap for the privacy of recorded traffic, not for compatibility.
3. **The root store license failed `cargo deny`.** `webpki-roots` has the license `CDLA-Permissive-2.0`. At the time of the spike, this license was not in the allowlist of `deny.toml`. HATOS uses `webpki-roots` and lists its license in its README. The options are:
   - Add `CDLA-Permissive-2.0` to `deny.toml`, as an exception for `webpki-roots` only. It is a permissive license for data, and the crate holds only the Mozilla root certificates.
   - Read the root store of the operating system with `rustls-native-certs`. HATOS can have no root store, so this option is not sufficient alone.
   **Decision (2026-12-10):** the maintainer added `CDLA-Permissive-2.0` to the allowlist of `deny.toml` for all crates. ECHeeweb uses `webpki-roots`.
4. **A false result in `native-check`.** The check reports `ring` 0.17.14 in the shipped graph on all eight targets, and `windows-sys` 0.52.0 on one target. `ring` is not built and not linked: `cargo tree -i ring` finds no path, the build output has no `ring` folder, and the binary has no `ring_core` symbol. The cause is the weak feature `ring?/alloc` of `rustls-webpki`. A weak feature puts the optional dependency in `Cargo.lock` and in the resolve of `cargo metadata`, but Cargo does not build it. The check must not trust the `cargo metadata` resolve for optional dependencies. Commit [b3c0a51](https://github.com/OpenHATOS/ECHeeweb/commit/b3c0a51) fixed the check on 2026-12-10. An optional dependency now counts only when an enabled feature turns it on.
5. **The `rustls` default features are dangerous.** The default features of `rustls` include `aws-lc-rs`, which is C code. Each crate must turn off the default features of `rustls`. The check of task M1.1 catches `aws-lc-sys` if a crate forgets.

## 7. Effect on the plan

- Task M1.2 uses `rustls` with `default-features = false` and `rustls-rustcrypto` `=0.1.0-pre.0`, as in this spike.
- Task M1.2 uses `webpki-roots` for the root store (finding 3).
- Task M1.1 changes `native-check`, so that it checks only the packages that Cargo builds. The fix of spike M0.1 is part of the same change.
- Task M5.7 puts the provider risk of section 2 in the release notes.

## 8. All results

The table is in the order of the Tranco list. The column "Host" shows the name that the spike used, if it is not the domain. The column "Detail" shows the HTTP status for a handshake that completed.

| Rank | Domain | Host | Result | TLS | Cipher suite | Group | Detail |
|---|---|---|---|---|---|---|---|
| 1 | `google.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 2 | `cloudflare.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 3 | `amazonaws.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 4 | `facebook.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 5 | `ezviz7.com` | `www.ezviz7.com` | TLS |  |  |  | Certificate expired in 2020 |
| 6 | `fbcdn.net` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 302 Found |
| 7 | `gstatic.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 8 | `googleapis.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 404 Not Found |
| 9 | `microsoft.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | secp256r1 | 301 Moved Permanently |
| 10 | `youtube.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 11 | `akamai.net` |  | DNS |  |  |  | No address for the name or for www |
| 12 | `apple.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Redirect |
| 13 | `instagram.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 14 | `hicloudcam.com` | `www.hicloudcam.com` | OK | 1.2 | ECDHE_RSA_WITH_AES_128_GCM_SHA256 | secp256r1 | 302 Found |
| 15 | `akamaiedge.net` |  | DNS |  |  |  | No address for the name or for www |
| 16 | `linkedin.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 200 OK |
| 17 | `azure.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 18 | `twitter.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 200 OK |
| 19 | `centinel-analytica.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 20 | `appsflyersdk.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 403 Forbidden |
| 21 | `akadns.net` |  | DNS |  |  |  | No address for the name or for www |
| 22 | `mail.ru` |  | CONNECT |  |  |  | Time-out |
| 23 | `googletagmanager.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 404 Not Found |
| 24 | `googlevideo.com` |  | TLS |  |  |  | Certificate is not valid for this name |
| 25 | `cloudfront.net` |  | DNS |  |  |  | No address for the name or for www |
| 26 | `gwfb.net` |  | DNS |  |  |  | No address for the name or for www |
| 27 | `domaincontrol.com` |  | CONNECT |  |  |  | Refused |
| 28 | `amazon.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 301 Moved Permanently |
| 29 | `office.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | secp384r1 | 301 Moved Permanently |
| 30 | `triplinkintl.com` | `www.triplinkintl.com` | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 302 Moved Temporarily |
| 31 | `sharepoint.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | secp384r1 | 301 Moved Permanently |
| 32 | `aaplimg.com` |  | DNS |  |  |  | No address for the name or for www |
| 33 | `dzen.ru` |  | CONNECT |  |  |  | Time-out |
| 34 | `github.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 200 OK |
| 35 | `live.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | secp384r1 | 301 Moved Permanently |
| 36 | `gtld-servers.net` |  | DNS |  |  |  | No address for the name or for www |
| 37 | `trafficmanager.net` |  | DNS |  |  |  | No address for the name or for www |
| 38 | `cloud.microsoft` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 39 | `wikipedia.org` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 40 | `netflix.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 405 Method Not Allowed |
| 41 | `office.net` |  | DNS |  |  |  | No address for the name or for www |
| 42 | `fastly.net` |  | OK | 1.2 | ECDHE_RSA_WITH_AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 43 | `apple-dns.net` |  | DNS |  |  |  | No address for the name or for www |
| 44 | `whatsapp.net` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 302 Found |
| 45 | `x.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 200 OK |
| 46 | `bing.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | secp384r1 | 301 Moved Permanently |
| 47 | `pv-cdn.net` |  | DNS |  |  |  | No address for the name or for www |
| 48 | `doubleclick.net` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 49 | `googleusercontent.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 404 Not Found |
| 50 | `youtu.be` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 303 See Other |
| 51 | `windows.net` |  | TLS |  |  |  | Certificate is not valid for this name |
| 52 | `googlesyndication.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 302 Found |
| 53 | `pinterest.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 308 Permanent Redirect |
| 54 | `h264.io` |  | DNS |  |  |  | No address for the name or for www |
| 55 | `cloudflare.net` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 56 | `zoom.us` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 57 | `goo.gl` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 400 Bad Request |
| 58 | `icloud.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 59 | `adobe.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 301 Moved Permanently |
| 60 | `wordpress.org` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 200 OK |
| 61 | `wa.me` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 302 Found |
| 62 | `whatsapp.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 302 Found |
| 63 | `tiktok.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 301 Moved Permanently |
| 64 | `microsoftonline.com` |  | DNS |  |  |  | No address for the name or for www |
| 65 | `gvt1.com` |  | DNS |  |  |  | No address for the name or for www |
| 66 | `gandi.net` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 67 | `skype.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 68 | `googledomains.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 69 | `windowsupdate.com` |  | DNS |  |  |  | No address for the name or for www |
| 70 | `yahoo.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 71 | `myfritz.net` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 302 Found |
| 72 | `digicert.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 73 | `a2z.com` |  | DNS |  |  |  | No address for the name or for www |
| 74 | `tiktokcdn.com` |  | DNS |  |  |  | No address for the name or for www |
| 75 | `edgekey.net` | `www.edgekey.net` | TLS |  |  |  | Certificate is not valid for this name |
| 76 | `lsrelayaccess.com` |  | CONNECT |  |  |  | Time-out |
| 77 | `spotify.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 78 | `opera.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 79 | `amazonvideo.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 80 | `b-cdn.net` |  | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 301 Moved Permanently |
| 81 | `roblox.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 308 Permanent Redirect |
| 82 | `vimeo.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 302 Found |
| 83 | `aws.dev` |  | DNS |  |  |  | No address for the name or for www |
| 84 | `baidu.com` |  | CONNECT |  |  |  | Time-out |
| 85 | `epicgames.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 86 | `qq.com` |  | CONNECT |  |  |  | Time-out |
| 87 | `ntp.org` |  | OK | 1.2 | ECDHE_RSA_WITH_AES_256_GCM_SHA384 | secp256r1 | 302 Found |
| 88 | `3gppnetwork.org` |  | DNS |  |  |  | No address for the name or for www |
| 89 | `tiktokv.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 404 Not Found |
| 90 | `cdninstagram.com` |  | DNS |  |  |  | No address for the name or for www |
| 91 | `workers.dev` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 92 | `dotaplabs.net` |  | DNS |  |  |  | No address for the name or for www |
| 93 | `nginx.org` |  | OK | 1.2 | ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 | X25519 | 200 OK |
| 94 | `mozilla.org` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 95 | `intuit.com` |  | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 301 Moved Permanently |
| 96 | `cdn77.org` |  | DNS |  |  |  | No address for the name or for www |
| 97 | `f5.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 98 | `blogspot.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 301 Moved Permanently |
| 99 | `t.me` |  | OK | 1.3 | AES_256_GCM_SHA384 | X25519 | 302 Found |
| 100 | `wordpress.com` |  | OK | 1.3 | AES_128_GCM_SHA256 | X25519 | 200 OK |

## 9. Spike code

The spike code is in the local scratch repository of the other M0 spikes. It is not published.
