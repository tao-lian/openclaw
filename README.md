[![OpenClaw Release Tracker](https://github.com/tao-lian/openclaw/actions/workflows/openclaw-tracker.yml/badge.svg)](https://github.com/tao-lian/openclaw/actions/workflows/openclaw-tracker.yml) [![Docker Build and Publish](https://github.com/tao-lian/openclaw/actions/workflows/docker-publish.yml/badge.svg?branch=main)](https://github.com/tao-lian/openclaw/actions/workflows/docker-publish.yml) [![Trivy Vulnerability Scan](https://github.com/tao-lian/openclaw/actions/workflows/trivy-scan.yml/badge.svg)](https://github.com/tao-lian/openclaw/actions/workflows/trivy-scan.yml)


# OpenClaw Docker

A ready-to-deploy Docker image for [OpenClaw](https://github.com/openclaw/openclaw). Inspired by [OpenClaw-Docker](https://github.com/phioranex/openclaw-docker).

# Auto Update & Security Scan

This repository tracks the upstream OpenClaw releases and automatically publishes updated Docker images.

- **Release tracking:** checks the official OpenClaw repo daily for new releases.
- **Build & publish:** when a new release is detected, builds and pushes a new image to `ghcr.io/tao-lian/openclaw:latest`.
- **Security scanning:** runs a nightly Trivy vulnerability scan against the latest image.

# Install

```bash
# Create a folder
mkdir -p data/.openclaw/workspace

# Pull image
docker pull ghcr.io/tao-lian/openclaw:latest

# Run onboarding (initial setup)
docker run -it --rm -v ./data:/home/node -p 18789:18789 ghcr.io/tao-lian/openclaw:latest onboard

# Start gateway
docker run -it --rm -v ./data:/home/node -p 18789:18789 ghcr.io/tao-lian/openclaw:latest gateway
```

# Links

- [OpenClaw Website](https://openclaw.ai/)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)

# Trivy Scan Report
**Date:** 2027-01-01 15:34:48.343342926 +0000 UTC m=+8.368160385


## Target: `ghcr.io/tao-lian/openclaw:latest (debian 13.7)`
**Type:** debian


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [CVE-2026-109518](https://avd.aquasec.com/nvd/cve-2026-109518) | 🟠 **HIGH** | `apt` | 3.0.4 | apt: apt: Remote code execution via hard link reuse during package download retries |
| [CVE-2026-8286](https://avd.aquasec.com/nvd/cve-2026-8286) | 🟠 **HIGH** | `curl` | 8.14.1-2+deb13u7 | curl: curl: Insecure connection establishment due to TLS configuration mismatch |
| [CVE-2026-8927](https://avd.aquasec.com/nvd/cve-2026-8927) | 🟠 **HIGH** | `curl` | 8.14.1-2+deb13u7 | curl: Information disclosure due to uncleared proxy authentication state |
| [CVE-2026-92392](https://avd.aquasec.com/nvd/cve-2026-92392) | 🟠 **HIGH** | `curl` | 8.14.1-2+deb13u7 | curl: curl: HTTP/2 upload Use-After-Free |
| [CVE-2026-8924](https://avd.aquasec.com/nvd/cve-2026-8924) | 🟡 **MEDIUM** | `curl` | 8.14.1-2+deb13u7 | curl: curl: Cookie injection via malicious HTTP server using super cookies |
| [CVE-2026-109518](https://avd.aquasec.com/nvd/cve-2026-109518) | 🟠 **HIGH** | `libapt-pkg7.0` | 3.0.4 | apt: apt: Remote code execution via hard link reuse during package download retries |
| [CVE-2026-111497](https://avd.aquasec.com/nvd/cve-2026-111497) | 🔴 **CRITICAL** | `libbrotli1` | 1.1.0-2+deb13u1 | brotli: Out-of-Bounds Write in Google Brotli Decoder |
| [CVE-2026-136270](https://avd.aquasec.com/nvd/cve-2026-136270) | 🟠 **HIGH** | `libc-bin` | 2.41-12+deb13u6 | glibc: Privilege escalation in AT_SECURE programs using OUTPUT_CHARSET environment variable |
| [CVE-2026-115819](https://avd.aquasec.com/nvd/cve-2026-115819) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u6 | glibc: glibc: Memory corruption via out-of-bounds write in wide scanf functions |
| [CVE-2026-121757](https://avd.aquasec.com/nvd/cve-2026-121757) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u6 | glibc: glibc: Denial of Service via out-of-bounds read in CP949 character conversion |
| [CVE-2026-121758](https://avd.aquasec.com/nvd/cve-2026-121758) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u6 | glibc: glibc: Denial of Service via out-of-bounds read in ISO-2022-CN-EXT decoder |
| [CVE-2026-124024](https://avd.aquasec.com/nvd/cve-2026-124024) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u6 | glibc: glibc: Denial of Service via buffer over-read during character conversion |
| [CVE-2026-18374](https://avd.aquasec.com/nvd/cve-2026-18374) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: glibc: Heap buffer overflow via attacker-controlled fopen mode string |
| [CVE-2026-19499](https://avd.aquasec.com/nvd/cve-2026-19499) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: Buffer Overflow in strfmon right-justification padding |
| [CVE-2026-19542](https://avd.aquasec.com/nvd/cve-2026-19542) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: Fix out-of-bounds array write in tdelete |
| [CVE-2026-5435](https://avd.aquasec.com/nvd/cve-2026-5435) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: glibc: Out-of-bounds write via TSIG record processing |
| [CVE-2026-6238](https://avd.aquasec.com/nvd/cve-2026-6238) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: glibc: Application crash or uninitialized memory read via crafted DNS response |
| [CVE-2026-6368](https://avd.aquasec.com/nvd/cve-2026-6368) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: glibc: Process abort due to invalid memory in wordexp |
| [CVE-2026-6791](https://avd.aquasec.com/nvd/cve-2026-6791) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: Glibc: Denial of Service via stack exhaustion during tilde expansion |
| [CVE-2026-77117](https://avd.aquasec.com/nvd/cve-2026-77117) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: Non-progress DoS in SHIFT_JISX0213 -&gt |
| [CVE-2026-80489](https://avd.aquasec.com/nvd/cve-2026-80489) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: Non-progress DoS in EUC_JISX0213 -> UCS-4 conversion state |
| [CVE-2026-84243](https://avd.aquasec.com/nvd/cve-2026-84243) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u6 | glibc: glibc: Arbitrary code execution via directory traversal in LANGUAGE environment variable |
| [CVE-2026-8674](https://avd.aquasec.com/nvd/cve-2026-8674) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: glibc DNS stub resolver: Denial of Service via long search domain in configuration |
| [CVE-2026-86805](https://avd.aquasec.com/nvd/cve-2026-86805) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: glibc: Privilege escalation and arbitrary code execution via TOCTOU race condition in dynamic loader |
| [CVE-2026-89092](https://avd.aquasec.com/nvd/cve-2026-89092) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: nscd stack overflow leads to degraded DNS resolution |
| [CVE-2026-95818](https://avd.aquasec.com/nvd/cve-2026-95818) | 🟡 **MEDIUM** | `libc-bin` | 2.41-12+deb13u5 | glibc: glibc: Local attacker can cause denial of service and information disclosure via stack-based buffer overflow. |
| [CVE-2026-136270](https://avd.aquasec.com/nvd/cve-2026-136270) | 🟠 **HIGH** | `libc6` | 2.41-12+deb13u6 | glibc: Privilege escalation in AT_SECURE programs using OUTPUT_CHARSET environment variable |
| [CVE-2026-115819](https://avd.aquasec.com/nvd/cve-2026-115819) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u6 | glibc: glibc: Memory corruption via out-of-bounds write in wide scanf functions |
| [CVE-2026-121757](https://avd.aquasec.com/nvd/cve-2026-121757) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u6 | glibc: glibc: Denial of Service via out-of-bounds read in CP949 character conversion |
| [CVE-2026-121758](https://avd.aquasec.com/nvd/cve-2026-121758) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u6 | glibc: glibc: Denial of Service via out-of-bounds read in ISO-2022-CN-EXT decoder |
| [CVE-2026-124024](https://avd.aquasec.com/nvd/cve-2026-124024) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u6 | glibc: glibc: Denial of Service via buffer over-read during character conversion |
| [CVE-2026-18374](https://avd.aquasec.com/nvd/cve-2026-18374) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: glibc: Heap buffer overflow via attacker-controlled fopen mode string |
| [CVE-2026-19499](https://avd.aquasec.com/nvd/cve-2026-19499) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: Buffer Overflow in strfmon right-justification padding |
| [CVE-2026-19542](https://avd.aquasec.com/nvd/cve-2026-19542) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: Fix out-of-bounds array write in tdelete |
| [CVE-2026-5435](https://avd.aquasec.com/nvd/cve-2026-5435) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: glibc: Out-of-bounds write via TSIG record processing |
| [CVE-2026-6238](https://avd.aquasec.com/nvd/cve-2026-6238) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: glibc: Application crash or uninitialized memory read via crafted DNS response |
| [CVE-2026-6368](https://avd.aquasec.com/nvd/cve-2026-6368) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: glibc: Process abort due to invalid memory in wordexp |
| [CVE-2026-6791](https://avd.aquasec.com/nvd/cve-2026-6791) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: Glibc: Denial of Service via stack exhaustion during tilde expansion |
| [CVE-2026-77117](https://avd.aquasec.com/nvd/cve-2026-77117) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: Non-progress DoS in SHIFT_JISX0213 -&gt |
| [CVE-2026-80489](https://avd.aquasec.com/nvd/cve-2026-80489) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: Non-progress DoS in EUC_JISX0213 -> UCS-4 conversion state |
| [CVE-2026-84243](https://avd.aquasec.com/nvd/cve-2026-84243) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u6 | glibc: glibc: Arbitrary code execution via directory traversal in LANGUAGE environment variable |
| [CVE-2026-8674](https://avd.aquasec.com/nvd/cve-2026-8674) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: glibc DNS stub resolver: Denial of Service via long search domain in configuration |
| [CVE-2026-86805](https://avd.aquasec.com/nvd/cve-2026-86805) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: glibc: Privilege escalation and arbitrary code execution via TOCTOU race condition in dynamic loader |
| [CVE-2026-89092](https://avd.aquasec.com/nvd/cve-2026-89092) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: nscd stack overflow leads to degraded DNS resolution |
| [CVE-2026-95818](https://avd.aquasec.com/nvd/cve-2026-95818) | 🟡 **MEDIUM** | `libc6` | 2.41-12+deb13u5 | glibc: glibc: Local attacker can cause denial of service and information disclosure via stack-based buffer overflow. |
| [CVE-2026-8286](https://avd.aquasec.com/nvd/cve-2026-8286) | 🟠 **HIGH** | `libcurl3t64-gnutls` | 8.14.1-2+deb13u7 | curl: curl: Insecure connection establishment due to TLS configuration mismatch |
| [CVE-2026-8927](https://avd.aquasec.com/nvd/cve-2026-8927) | 🟠 **HIGH** | `libcurl3t64-gnutls` | 8.14.1-2+deb13u7 | curl: Information disclosure due to uncleared proxy authentication state |
| [CVE-2026-92392](https://avd.aquasec.com/nvd/cve-2026-92392) | 🟠 **HIGH** | `libcurl3t64-gnutls` | 8.14.1-2+deb13u7 | curl: curl: HTTP/2 upload Use-After-Free |
| [CVE-2026-8924](https://avd.aquasec.com/nvd/cve-2026-8924) | 🟡 **MEDIUM** | `libcurl3t64-gnutls` | 8.14.1-2+deb13u7 | curl: curl: Cookie injection via malicious HTTP server using super cookies |
| [CVE-2026-8286](https://avd.aquasec.com/nvd/cve-2026-8286) | 🟠 **HIGH** | `libcurl4t64` | 8.14.1-2+deb13u7 | curl: curl: Insecure connection establishment due to TLS configuration mismatch |
| [CVE-2026-8927](https://avd.aquasec.com/nvd/cve-2026-8927) | 🟠 **HIGH** | `libcurl4t64` | 8.14.1-2+deb13u7 | curl: Information disclosure due to uncleared proxy authentication state |
| [CVE-2026-92392](https://avd.aquasec.com/nvd/cve-2026-92392) | 🟠 **HIGH** | `libcurl4t64` | 8.14.1-2+deb13u7 | curl: curl: HTTP/2 upload Use-After-Free |
| [CVE-2026-8924](https://avd.aquasec.com/nvd/cve-2026-8924) | 🟡 **MEDIUM** | `libcurl4t64` | 8.14.1-2+deb13u7 | curl: curl: Cookie injection via malicious HTTP server using super cookies |
| [CVE-2026-66046](https://avd.aquasec.com/nvd/cve-2026-66046) | 🟠 **HIGH** | `libexpat1` | 2.9.0-1~deb13u1 | expat: Expat: Denial of Service via quadratic complexity in attribute processing |
| [CVE-2026-76956](https://avd.aquasec.com/nvd/cve-2026-76956) | 🟠 **HIGH** | `libexpat1` | 2.9.0-1~deb13u1 | libexpat: libexpat: Denial of Service via hash flooding attack with crafted XML |
| [CVE-2026-76957](https://avd.aquasec.com/nvd/cve-2026-76957) | 🟠 **HIGH** | `libexpat1` | 2.9.0-1~deb13u1 | libexpat: libexpat: Memory corruption vulnerability allows arbitrary code execution or denial of service |
| [CVE-2026-77214](https://avd.aquasec.com/nvd/cve-2026-77214) | 🟠 **HIGH** | `libexpat1` | 2.9.0-1~deb13u1 | expat: expat: Information disclosure via heap buffer over-read in XML_ParseBuffer |
| [CVE-2026-93990](https://avd.aquasec.com/nvd/cve-2026-93990) | 🟠 **HIGH** | `libexpat1` | 2.9.0-1~deb13u1 | expat: Expat: XML Injection via Malformed UTF-16 Input |
| [CVE-2026-102633](https://avd.aquasec.com/nvd/cve-2026-102633) | 🟡 **MEDIUM** | `libexpat1` | 2.9.0-1~deb13u1 | expat: expat: Denial of Service via integer overflow in expat_realloc |
| [CVE-2026-107364](https://avd.aquasec.com/nvd/cve-2026-107364) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC DoS based on ASN.1 decoder read overrun |
| [CVE-2026-112315](https://avd.aquasec.com/nvd/cve-2026-112315) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS in RPCSEC_GSS buffer decode failure |
| [CVE-2026-112316](https://avd.aquasec.com/nvd/cve-2026-112316) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory leak DoS in xdr_krb5_tl_data() decode failure |
| [CVE-2026-112317](https://avd.aquasec.com/nvd/cve-2026-112317) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated memory leak DoS in KDB keytab key decryption error path |
| [CVE-2026-112318](https://avd.aquasec.com/nvd/cve-2026-112318) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated DoS exploiting dereference of null policy name pointers |
| [CVE-2026-112319](https://avd.aquasec.com/nvd/cve-2026-112319) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory exhaustion DoS via unbounded RPC XDR allocation |
| [CVE-2026-112320](https://avd.aquasec.com/nvd/cve-2026-112320) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via GSS-RPC auth flavor switching |
| [CVE-2026-112321](https://avd.aquasec.com/nvd/cve-2026-112321) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via AUTH_GSSAPI_INIT error paths |
| [CVE-2026-112322](https://avd.aquasec.com/nvd/cve-2026-112322) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated CPU DoS via AUTH_GSSAPI client states cleanup |
| [CVE-2026-112323](https://avd.aquasec.com/nvd/cve-2026-112323) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory exhaustion via failed AUTH_GSSAPI_INIT requests |
| [CVE-2026-118380](https://avd.aquasec.com/nvd/cve-2026-118380) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: kadmind: request alteration and protected information disclosure |
| [CVE-2026-119079](https://avd.aquasec.com/nvd/cve-2026-119079) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated CPU DoS via quadratic ASN.1 SEQUENCE OF decoding |
| [CVE-2026-71199](https://avd.aquasec.com/nvd/cve-2026-71199) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: Alteration of authentication indicators in CAMMAC container |
| [CVE-2026-71200](https://avd.aquasec.com/nvd/cve-2026-71200) | 🟠 **HIGH** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC NULL pointer dereference KDC DoS via crafted PKINIT pre-auth request |
| [CVE-2026-107884](https://avd.aquasec.com/nvd/cve-2026-107884) | 🟡 **MEDIUM** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: Unauthorized key reset of protected principal via kpasswd |
| [CVE-2026-111423](https://avd.aquasec.com/nvd/cve-2026-111423) | 🟡 **MEDIUM** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: Improper authorization via flawed PAC checksum verification |
| [CVE-2026-112314](https://avd.aquasec.com/nvd/cve-2026-112314) | 🟡 **MEDIUM** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: MIT krb5 GSS-RPC client memory leak on XID mismatch retries |
| [CVE-2026-11850](https://avd.aquasec.com/nvd/cve-2026-11850) | 🟡 **MEDIUM** | `libgssapi-krb5-2` | 1.21.3-5+deb13u2 | krb5: krb5: integer underflow in berval2tl_data() leads to heap out-of-bounds read |
| [CVE-2026-107364](https://avd.aquasec.com/nvd/cve-2026-107364) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC DoS based on ASN.1 decoder read overrun |
| [CVE-2026-112315](https://avd.aquasec.com/nvd/cve-2026-112315) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS in RPCSEC_GSS buffer decode failure |
| [CVE-2026-112316](https://avd.aquasec.com/nvd/cve-2026-112316) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory leak DoS in xdr_krb5_tl_data() decode failure |
| [CVE-2026-112317](https://avd.aquasec.com/nvd/cve-2026-112317) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated memory leak DoS in KDB keytab key decryption error path |
| [CVE-2026-112318](https://avd.aquasec.com/nvd/cve-2026-112318) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated DoS exploiting dereference of null policy name pointers |
| [CVE-2026-112319](https://avd.aquasec.com/nvd/cve-2026-112319) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory exhaustion DoS via unbounded RPC XDR allocation |
| [CVE-2026-112320](https://avd.aquasec.com/nvd/cve-2026-112320) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via GSS-RPC auth flavor switching |
| [CVE-2026-112321](https://avd.aquasec.com/nvd/cve-2026-112321) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via AUTH_GSSAPI_INIT error paths |
| [CVE-2026-112322](https://avd.aquasec.com/nvd/cve-2026-112322) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated CPU DoS via AUTH_GSSAPI client states cleanup |
| [CVE-2026-112323](https://avd.aquasec.com/nvd/cve-2026-112323) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory exhaustion via failed AUTH_GSSAPI_INIT requests |
| [CVE-2026-118380](https://avd.aquasec.com/nvd/cve-2026-118380) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: kadmind: request alteration and protected information disclosure |
| [CVE-2026-119079](https://avd.aquasec.com/nvd/cve-2026-119079) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated CPU DoS via quadratic ASN.1 SEQUENCE OF decoding |
| [CVE-2026-71199](https://avd.aquasec.com/nvd/cve-2026-71199) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: Alteration of authentication indicators in CAMMAC container |
| [CVE-2026-71200](https://avd.aquasec.com/nvd/cve-2026-71200) | 🟠 **HIGH** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC NULL pointer dereference KDC DoS via crafted PKINIT pre-auth request |
| [CVE-2026-107884](https://avd.aquasec.com/nvd/cve-2026-107884) | 🟡 **MEDIUM** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: Unauthorized key reset of protected principal via kpasswd |
| [CVE-2026-111423](https://avd.aquasec.com/nvd/cve-2026-111423) | 🟡 **MEDIUM** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: Improper authorization via flawed PAC checksum verification |
| [CVE-2026-112314](https://avd.aquasec.com/nvd/cve-2026-112314) | 🟡 **MEDIUM** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 GSS-RPC client memory leak on XID mismatch retries |
| [CVE-2026-11850](https://avd.aquasec.com/nvd/cve-2026-11850) | 🟡 **MEDIUM** | `libk5crypto3` | 1.21.3-5+deb13u2 | krb5: krb5: integer underflow in berval2tl_data() leads to heap out-of-bounds read |
| [CVE-2026-107364](https://avd.aquasec.com/nvd/cve-2026-107364) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC DoS based on ASN.1 decoder read overrun |
| [CVE-2026-112315](https://avd.aquasec.com/nvd/cve-2026-112315) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS in RPCSEC_GSS buffer decode failure |
| [CVE-2026-112316](https://avd.aquasec.com/nvd/cve-2026-112316) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory leak DoS in xdr_krb5_tl_data() decode failure |
| [CVE-2026-112317](https://avd.aquasec.com/nvd/cve-2026-112317) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated memory leak DoS in KDB keytab key decryption error path |
| [CVE-2026-112318](https://avd.aquasec.com/nvd/cve-2026-112318) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated DoS exploiting dereference of null policy name pointers |
| [CVE-2026-112319](https://avd.aquasec.com/nvd/cve-2026-112319) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory exhaustion DoS via unbounded RPC XDR allocation |
| [CVE-2026-112320](https://avd.aquasec.com/nvd/cve-2026-112320) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via GSS-RPC auth flavor switching |
| [CVE-2026-112321](https://avd.aquasec.com/nvd/cve-2026-112321) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via AUTH_GSSAPI_INIT error paths |
| [CVE-2026-112322](https://avd.aquasec.com/nvd/cve-2026-112322) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated CPU DoS via AUTH_GSSAPI client states cleanup |
| [CVE-2026-112323](https://avd.aquasec.com/nvd/cve-2026-112323) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory exhaustion via failed AUTH_GSSAPI_INIT requests |
| [CVE-2026-118380](https://avd.aquasec.com/nvd/cve-2026-118380) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: kadmind: request alteration and protected information disclosure |
| [CVE-2026-119079](https://avd.aquasec.com/nvd/cve-2026-119079) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated CPU DoS via quadratic ASN.1 SEQUENCE OF decoding |
| [CVE-2026-71199](https://avd.aquasec.com/nvd/cve-2026-71199) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: Alteration of authentication indicators in CAMMAC container |
| [CVE-2026-71200](https://avd.aquasec.com/nvd/cve-2026-71200) | 🟠 **HIGH** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC NULL pointer dereference KDC DoS via crafted PKINIT pre-auth request |
| [CVE-2026-107884](https://avd.aquasec.com/nvd/cve-2026-107884) | 🟡 **MEDIUM** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: Unauthorized key reset of protected principal via kpasswd |
| [CVE-2026-111423](https://avd.aquasec.com/nvd/cve-2026-111423) | 🟡 **MEDIUM** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: Improper authorization via flawed PAC checksum verification |
| [CVE-2026-112314](https://avd.aquasec.com/nvd/cve-2026-112314) | 🟡 **MEDIUM** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: MIT krb5 GSS-RPC client memory leak on XID mismatch retries |
| [CVE-2026-11850](https://avd.aquasec.com/nvd/cve-2026-11850) | 🟡 **MEDIUM** | `libkrb5-3` | 1.21.3-5+deb13u2 | krb5: krb5: integer underflow in berval2tl_data() leads to heap out-of-bounds read |
| [CVE-2026-107364](https://avd.aquasec.com/nvd/cve-2026-107364) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC DoS based on ASN.1 decoder read overrun |
| [CVE-2026-112315](https://avd.aquasec.com/nvd/cve-2026-112315) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS in RPCSEC_GSS buffer decode failure |
| [CVE-2026-112316](https://avd.aquasec.com/nvd/cve-2026-112316) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory leak DoS in xdr_krb5_tl_data() decode failure |
| [CVE-2026-112317](https://avd.aquasec.com/nvd/cve-2026-112317) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated memory leak DoS in KDB keytab key decryption error path |
| [CVE-2026-112318](https://avd.aquasec.com/nvd/cve-2026-112318) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated DoS exploiting dereference of null policy name pointers |
| [CVE-2026-112319](https://avd.aquasec.com/nvd/cve-2026-112319) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind authenticated memory exhaustion DoS via unbounded RPC XDR allocation |
| [CVE-2026-112320](https://avd.aquasec.com/nvd/cve-2026-112320) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via GSS-RPC auth flavor switching |
| [CVE-2026-112321](https://avd.aquasec.com/nvd/cve-2026-112321) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory leak DoS via AUTH_GSSAPI_INIT error paths |
| [CVE-2026-112322](https://avd.aquasec.com/nvd/cve-2026-112322) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated CPU DoS via AUTH_GSSAPI client states cleanup |
| [CVE-2026-112323](https://avd.aquasec.com/nvd/cve-2026-112323) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 kadmind unauthenticated memory exhaustion via failed AUTH_GSSAPI_INIT requests |
| [CVE-2026-118380](https://avd.aquasec.com/nvd/cve-2026-118380) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: kadmind: request alteration and protected information disclosure |
| [CVE-2026-119079](https://avd.aquasec.com/nvd/cve-2026-119079) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 KDC unauthenticated CPU DoS via quadratic ASN.1 SEQUENCE OF decoding |
| [CVE-2026-71199](https://avd.aquasec.com/nvd/cve-2026-71199) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: Alteration of authentication indicators in CAMMAC container |
| [CVE-2026-71200](https://avd.aquasec.com/nvd/cve-2026-71200) | 🟠 **HIGH** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: Unauthenticated KDC NULL pointer dereference KDC DoS via crafted PKINIT pre-auth request |
| [CVE-2026-107884](https://avd.aquasec.com/nvd/cve-2026-107884) | 🟡 **MEDIUM** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: Unauthorized key reset of protected principal via kpasswd |
| [CVE-2026-111423](https://avd.aquasec.com/nvd/cve-2026-111423) | 🟡 **MEDIUM** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: Improper authorization via flawed PAC checksum verification |
| [CVE-2026-112314](https://avd.aquasec.com/nvd/cve-2026-112314) | 🟡 **MEDIUM** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: MIT krb5 GSS-RPC client memory leak on XID mismatch retries |
| [CVE-2026-11850](https://avd.aquasec.com/nvd/cve-2026-11850) | 🟡 **MEDIUM** | `libkrb5support0` | 1.21.3-5+deb13u2 | krb5: krb5: integer underflow in berval2tl_data() leads to heap out-of-bounds read |
| [CVE-2026-58055](https://avd.aquasec.com/nvd/cve-2026-58055) | 🟡 **MEDIUM** | `libnghttp2-14` | 1.64.0-1.1+deb13u2 | nghttp2: nghttp2: HTTP Request/Response Smuggling and Response-Queue Poisoning via ambiguous HTTP/1.1 Upgrade requests |
| [CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494) | 🟠 **HIGH** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via unbounded QUIC frame queueing |
| [CVE-2026-124709](https://avd.aquasec.com/nvd/cve-2026-124709) | 🟠 **HIGH** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via memory leak in QUIC stream handling |
| [CVE-2026-107496](https://avd.aquasec.com/nvd/cve-2026-107496) | 🟡 **MEDIUM** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via crafted EC certificate in CMS encryption |
| [CVE-2026-121482](https://avd.aquasec.com/nvd/cve-2026-121482) | 🟡 **MEDIUM** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via crafted CMS or PKCS#7 SignedData message |
| [CVE-2026-35190](https://avd.aquasec.com/nvd/cve-2026-35190) | 🟡 **MEDIUM** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via out-of-bounds read during TLS key-share processing |
| [CVE-2026-84786](https://avd.aquasec.com/nvd/cve-2026-84786) | 🟡 **MEDIUM** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via NULL pointer dereference during DANE TLSA record processing |
| [CVE-2026-95691](https://avd.aquasec.com/nvd/cve-2026-95691) | 🟡 **MEDIUM** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via overlapping QUIC CRYPTO frame processing |
| [CVE-2026-95692](https://avd.aquasec.com/nvd/cve-2026-95692) | 🟡 **MEDIUM** | `libssl3t64` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via out-of-bounds read in AES-GCM-SIV |
| [CVE-2026-124851](https://avd.aquasec.com/nvd/cve-2026-124851) | 🟠 **HIGH** | `libzstd1` | 1.5.7+dfsg-1+deb13u1 | zstd: Zstandard Information Disclosure via Uninitialized Buffer |
| [CVE-2026-150246](https://avd.aquasec.com/nvd/cve-2026-150246) | 🟠 **HIGH** | `login.defs` | 1:4.17.5-0+deb13u1 | shadow-utils: shadow-utils: LPE via AccountsService and shadow-utils - Prefix symlink race to root |
| [CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494) | 🟠 **HIGH** | `openssl` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via unbounded QUIC frame queueing |
| [CVE-2026-124709](https://avd.aquasec.com/nvd/cve-2026-124709) | 🟠 **HIGH** | `openssl` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via memory leak in QUIC stream handling |
| [CVE-2026-107496](https://avd.aquasec.com/nvd/cve-2026-107496) | 🟡 **MEDIUM** | `openssl` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via crafted EC certificate in CMS encryption |
| [CVE-2026-121482](https://avd.aquasec.com/nvd/cve-2026-121482) | 🟡 **MEDIUM** | `openssl` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via crafted CMS or PKCS#7 SignedData message |
| [CVE-2026-35190](https://avd.aquasec.com/nvd/cve-2026-35190) | 🟡 **MEDIUM** | `openssl` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via out-of-bounds read during TLS key-share processing |
| [CVE-2026-84786](https://avd.aquasec.com/nvd/cve-2026-84786) | 🟡 **MEDIUM** | `openssl` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via NULL pointer dereference during DANE TLSA record processing |
| [CVE-2026-95691](https://avd.aquasec.com/nvd/cve-2026-95691) | 🟡 **MEDIUM** | `openssl` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via overlapping QUIC CRYPTO frame processing |
| [CVE-2026-95692](https://avd.aquasec.com/nvd/cve-2026-95692) | 🟡 **MEDIUM** | `openssl` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via out-of-bounds read in AES-GCM-SIV |
| [CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494) | 🟠 **HIGH** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via unbounded QUIC frame queueing |
| [CVE-2026-124709](https://avd.aquasec.com/nvd/cve-2026-124709) | 🟠 **HIGH** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via memory leak in QUIC stream handling |
| [CVE-2026-107496](https://avd.aquasec.com/nvd/cve-2026-107496) | 🟡 **MEDIUM** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via crafted EC certificate in CMS encryption |
| [CVE-2026-121482](https://avd.aquasec.com/nvd/cve-2026-121482) | 🟡 **MEDIUM** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via crafted CMS or PKCS#7 SignedData message |
| [CVE-2026-35190](https://avd.aquasec.com/nvd/cve-2026-35190) | 🟡 **MEDIUM** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via out-of-bounds read during TLS key-share processing |
| [CVE-2026-84786](https://avd.aquasec.com/nvd/cve-2026-84786) | 🟡 **MEDIUM** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via NULL pointer dereference during DANE TLSA record processing |
| [CVE-2026-95691](https://avd.aquasec.com/nvd/cve-2026-95691) | 🟡 **MEDIUM** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: openssl: Denial of Service via overlapping QUIC CRYPTO frame processing |
| [CVE-2026-95692](https://avd.aquasec.com/nvd/cve-2026-95692) | 🟡 **MEDIUM** | `openssl-provider-legacy` | 3.5.10-1~deb13u1 | openssl: OpenSSL: Denial of Service via out-of-bounds read in AES-GCM-SIV |
| [CVE-2026-150246](https://avd.aquasec.com/nvd/cve-2026-150246) | 🟠 **HIGH** | `passwd` | 1:4.17.5-0+deb13u1 | shadow-utils: shadow-utils: LPE via AccountsService and shadow-utils - Prefix symlink race to root |
| [CVE-2026-150135](https://avd.aquasec.com/nvd/cve-2026-150135) | 🟠 **HIGH** | `sudo` | 1.9.16p2-3+deb13u8 | sudo: sudo: Denial of Service via NULL pointer dereference in sudo_logsrvd |
| [CVE-2026-155025](https://avd.aquasec.com/nvd/cve-2026-155025) | 🟠 **HIGH** | `sudo` | 1.9.16p2-3+deb13u8 | sudo: sudo: Denial of Service via command intercept handshake bypass |
| [CVE-2026-155918](https://avd.aquasec.com/nvd/cve-2026-155918) | 🟠 **HIGH** | `sudo` | 1.9.16p2-3+deb13u8 | sudo: sudo: Privilege escalation via SSSD query failure handling |
| [CVE-2026-96512](https://avd.aquasec.com/nvd/cve-2026-96512) | 🟠 **HIGH** | `sudo` | 1.9.16p2-3+deb13u5 | sudo: sudo: TZ environment variable allows bypass of NOTBEFORE/NOTAFTER time-based authorization |
| [CVE-2026-149763](https://avd.aquasec.com/nvd/cve-2026-149763) | 🟡 **MEDIUM** | `sudo` | 1.9.16p2-3+deb13u8 | Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulner ... |
| [CVE-2026-85091](https://avd.aquasec.com/nvd/cve-2026-85091) | 🟠 **HIGH** | `zlib1g` | 1:1.3.dfsg+really1.3.1-1+deb13u1 | zlib: zlib: Heap buffer overflow in gz_vacate() allows arbitrary code execution |
| [CVE-2026-27171](https://avd.aquasec.com/nvd/cve-2026-27171) | 🟡 **MEDIUM** | `zlib1g` | 1:1.3.dfsg+really1.3.1-1+deb13u1 | zlib: zlib: Denial of Service via infinite loop in CRC32 combine functions |



*No misconfigurations found.*



*No secrets found.*


---

## Target: `Node.js`
**Type:** node-pkg


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [CVE-2026-109461](https://avd.aquasec.com/nvd/cve-2026-109461) | 🟠 **HIGH** | `@azure/msal-node` | 7.1.0 | MSAL Node authorization code flow may disclose parameters to an attacker-controlled endpoint |
| [CVE-2026-109461](https://avd.aquasec.com/nvd/cve-2026-109461) | 🟠 **HIGH** | `@azure/msal-node` | 7.1.0 | MSAL Node authorization code flow may disclose parameters to an attacker-controlled endpoint |
| [CVE-2026-118663](https://avd.aquasec.com/nvd/cve-2026-118663) | 🟡 **MEDIUM** | `@hono/node-server` | 2.1.3 | node-server: node-server: Security middleware bypass via double path decoding in serveStatic |
| [CVE-2026-126210](https://avd.aquasec.com/nvd/cve-2026-126210) | 🟡 **MEDIUM** | `@hono/node-server` | 2.1.6, 1.19.18 | @hono/node-server: Backslash in the request path is parsed as a path separator, bypassing path-based access control at a reverse proxy |
| [CVE-2026-126343](https://avd.aquasec.com/nvd/cve-2026-126343) | 🟡 **MEDIUM** | `@hono/node-server` | 2.1.6 | @hono/node-server: Unhandled `ECONNRESET` on the socket during an asynchronous WebSocket upgrade crashes the process |
| [CVE-2026-111769](https://avd.aquasec.com/nvd/cve-2026-111769) | 🟡 **MEDIUM** | `@modelcontextprotocol/client` | 2.3.0 | @modelcontextprotocol/sdk: @modelcontextprotocol/client: Model Context Protocol TypeScript SDK: Sensitive information disclosure via cross-origin redirects |
| [CVE-2026-111767](https://avd.aquasec.com/nvd/cve-2026-111767) | 🟠 **HIGH** | `@modelcontextprotocol/sdk` | 1.32.0 | @modelcontextprotocol/sdk: @modelcontextprotocol/sdk: Unauthorized cross-session task access via taskStore |
| [CVE-2026-111768](https://avd.aquasec.com/nvd/cve-2026-111768) | 🟠 **HIGH** | `@modelcontextprotocol/sdk` | 1.32.0 | @modelcontextprotocol/sdk: @modelcontextprotocol/server: Model Context Protocol TypeScript SDK: Denial of service via memory exhaustion from crafted HTTP requests |
| [CVE-2026-111769](https://avd.aquasec.com/nvd/cve-2026-111769) | 🟡 **MEDIUM** | `@modelcontextprotocol/sdk` | 1.32.0 | @modelcontextprotocol/sdk: @modelcontextprotocol/client: Model Context Protocol TypeScript SDK: Sensitive information disclosure via cross-origin redirects |
| [CVE-2026-111771](https://avd.aquasec.com/nvd/cve-2026-111771) | 🟡 **MEDIUM** | `@modelcontextprotocol/sdk` | 1.32.0 | @modelcontextprotocol/sdk: @modelcontextprotocol/server: @modelcontextprotocol/express: @modelcontextprotocol/server-legacy: Model Context Protocol TypeScript SDK: Authentication bypass via missing token audience validation |
| [CVE-2026-112948](https://avd.aquasec.com/nvd/cve-2026-112948) | 🟡 **MEDIUM** | `@vitest/browser` | 5.0.5 | vitest: vitest: Information disclosure via improper file access restrictions |
| [CVE-2026-112948](https://avd.aquasec.com/nvd/cve-2026-112948) | 🟡 **MEDIUM** | `@vitest/browser` | 5.0.5 | vitest: vitest: Information disclosure via improper file access restrictions |
| [CVE-2026-112949](https://avd.aquasec.com/nvd/cve-2026-112949) | 🟡 **MEDIUM** | `@vitest/mocker` | 4.1.12, 5.0.3 | vitest: Vitest: Cross-site scripting via unescaped mock module URL |
| [CVE-2026-112949](https://avd.aquasec.com/nvd/cve-2026-112949) | 🟡 **MEDIUM** | `@vitest/mocker` | 4.1.12, 5.0.3 | vitest: Vitest: Cross-site scripting via unescaped mock module URL |
| [CVE-2026-112950](https://avd.aquasec.com/nvd/cve-2026-112950) | 🟡 **MEDIUM** | `@vitest/mocker` | 4.1.12, 5.0.3 | mocker: Vitest mocker: Arbitrary file read via path traversal on Windows |
| [CVE-2026-112950](https://avd.aquasec.com/nvd/cve-2026-112950) | 🟡 **MEDIUM** | `@vitest/mocker` | 4.1.12, 5.0.3 | mocker: Vitest mocker: Arbitrary file read via path traversal on Windows |
| [CVE-2026-112948](https://avd.aquasec.com/nvd/cve-2026-112948) | 🟡 **MEDIUM** | `@vitest/ui` | 5.0.5 | vitest: vitest: Information disclosure via improper file access restrictions |
| [CVE-2026-83605](https://avd.aquasec.com/nvd/cve-2026-83605) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.9.11, 0.8.14 | xmldom: @xmldom/xmldom: xmldom: Attribute injection allows client-side script execution |
| [CVE-2026-83607](https://avd.aquasec.com/nvd/cve-2026-83607) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.9.11, 0.8.14 | xmldom: xmldom: Cross-site scripting via unvalidated element name injection |
| [CVE-2026-83608](https://avd.aquasec.com/nvd/cve-2026-83608) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.8.15, 0.9.12 | xmldom: @xmldom/xmldom: xmldom: XML Markup Injection via DocType Name Bypass |
| [CVE-2026-83613](https://avd.aquasec.com/nvd/cve-2026-83613) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.8.15, 0.9.12 | xmldom: @xmldom/xmldom: xmldom: Denial of Service due to quadratic-time attribute processing |
| [CVE-2026-83614](https://avd.aquasec.com/nvd/cve-2026-83614) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.8.15, 0.9.12 | xmldom: @xmldom/xmldom: xmldom: Denial of Service via quadratic-time XML parsing |
| [CVE-2026-83615](https://avd.aquasec.com/nvd/cve-2026-83615) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.8.15, 0.9.12 | xmldom: @xmldom/xmldom: xmldom: Denial of Service via quadratic memory consumption |
| [CVE-2026-83616](https://avd.aquasec.com/nvd/cve-2026-83616) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.8.15, 0.9.12 | xmldom: xmldom: XML Structure Injection via Unvalidated Processing Instruction Targets |
| [CVE-2026-83619](https://avd.aquasec.com/nvd/cve-2026-83619) | 🟠 **HIGH** | `@xmldom/xmldom` | 0.8.15 | @xmldom/xmldom: xmldom: Denial of Service via crafted XML input |
| [CVE-2026-83610](https://avd.aquasec.com/nvd/cve-2026-83610) | 🟡 **MEDIUM** | `@xmldom/xmldom` | 0.8.15, 0.9.12 | xmldom: @xmldom/xmldom: xmldom: XML fragment injection via invalid EntityReference serialization |
| [CVE-2026-83611](https://avd.aquasec.com/nvd/cve-2026-83611) | 🟡 **MEDIUM** | `@xmldom/xmldom` | 0.8.15, 0.9.12 | xmldom: xmldom: Malformed XML end tag parsing leads to content discard and security bypass |
| [CVE-2026-139876](https://avd.aquasec.com/nvd/cve-2026-139876) | 🟠 **HIGH** | `axios` | 1.21.0 | Axios 1.7.6 before 1.21.0 contains a prototype pollution gadget in the ... |
| [CVE-2026-144616](https://avd.aquasec.com/nvd/cve-2026-144616) | 🟡 **MEDIUM** | `axios` | 0.36.0, 1.22.0 | Axios before 0.36.0 and 1.x before 1.22.0 contains an allowAbsoluteUrl ... |
| [CVE-2026-111181](https://avd.aquasec.com/nvd/cve-2026-111181) | 🟠 **HIGH** | `body-parser` | 2.4.0, 1.20.9 | body-parser: body-parser: Denial of Service via unhandled decompression stream error |
| [CVE-2026-102276](https://avd.aquasec.com/nvd/cve-2026-102276) | 🟠 **HIGH** | `brace-expansion` | 5.0.10, 3.0.7, 2.1.5, 1.1.19 | brace-expansion: brace-expansion: Denial of Service via stack exhaustion from crafted brace patterns |
| [CVE-2026-102276](https://avd.aquasec.com/nvd/cve-2026-102276) | 🟠 **HIGH** | `brace-expansion` | 5.0.10, 3.0.7, 2.1.5, 1.1.19 | brace-expansion: brace-expansion: Denial of Service via stack exhaustion from crafted brace patterns |
| [CVE-2026-102278](https://avd.aquasec.com/nvd/cve-2026-102278) | 🟠 **HIGH** | `brace-expansion` | 5.0.11, 3.0.8, 2.1.6, 1.1.20 | brace-expansion: brace-expansion: Denial of Service via uncontrolled recursion in nested brace patterns |
| [CVE-2026-102278](https://avd.aquasec.com/nvd/cve-2026-102278) | 🟠 **HIGH** | `brace-expansion` | 5.0.11, 3.0.8, 2.1.6, 1.1.20 | brace-expansion: brace-expansion: Denial of Service via uncontrolled recursion in nested brace patterns |
| [CVE-2026-14257](https://avd.aquasec.com/nvd/cve-2026-14257) | 🟠 **HIGH** | `brace-expansion` | 5.0.8, 3.0.3, 2.1.3, 1.1.17 | brace-expansion: Brace-expansion: Denial of Service via memory exhaustion in expand() function |
| [CVE-2026-14257](https://avd.aquasec.com/nvd/cve-2026-14257) | 🟠 **HIGH** | `brace-expansion` | 5.0.8, 3.0.3, 2.1.3, 1.1.17 | brace-expansion: Brace-expansion: Denial of Service via memory exhaustion in expand() function |
| [CVE-2026-69152](https://avd.aquasec.com/nvd/cve-2026-69152) | 🟠 **HIGH** | `brace-expansion` | 1.1.18, 2.1.4, 3.0.6, 5.0.9 | brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation |
| [CVE-2026-69152](https://avd.aquasec.com/nvd/cve-2026-69152) | 🟠 **HIGH** | `brace-expansion` | 1.1.18, 2.1.4, 3.0.6, 5.0.9 | brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation |
| [CVE-2026-102277](https://avd.aquasec.com/nvd/cve-2026-102277) | 🟡 **MEDIUM** | `brace-expansion` | 5.0.12, 3.0.9, 2.1.7, 1.1.21 | brace-expansion: brace-expansion: Denial of Service via crafted brace patterns |
| [CVE-2026-102277](https://avd.aquasec.com/nvd/cve-2026-102277) | 🟡 **MEDIUM** | `brace-expansion` | 5.0.12, 3.0.9, 2.1.7, 1.1.21 | brace-expansion: brace-expansion: Denial of Service via crafted brace patterns |
| [CVE-2026-102276](https://avd.aquasec.com/nvd/cve-2026-102276) | 🟠 **HIGH** | `brace-expansion` | 5.0.10, 3.0.7, 2.1.5, 1.1.19 | brace-expansion: brace-expansion: Denial of Service via stack exhaustion from crafted brace patterns |
| [CVE-2026-102278](https://avd.aquasec.com/nvd/cve-2026-102278) | 🟠 **HIGH** | `brace-expansion` | 5.0.11, 3.0.8, 2.1.6, 1.1.20 | brace-expansion: brace-expansion: Denial of Service via uncontrolled recursion in nested brace patterns |
| [CVE-2026-102277](https://avd.aquasec.com/nvd/cve-2026-102277) | 🟡 **MEDIUM** | `brace-expansion` | 5.0.12, 3.0.9, 2.1.7, 1.1.21 | brace-expansion: brace-expansion: Denial of Service via crafted brace patterns |
| [CVE-2026-137199](https://avd.aquasec.com/nvd/cve-2026-137199) | 🔴 **CRITICAL** | `cross-spawn` | 7.1.0, 6.0.7 | cross-spawn: cross-spawn: Command injection on Windows when spawning batch files |
| [CVE-2026-137199](https://avd.aquasec.com/nvd/cve-2026-137199) | 🔴 **CRITICAL** | `cross-spawn` | 7.1.0, 6.0.7 | cross-spawn: cross-spawn: Command injection on Windows when spawning batch files |
| [CVE-2026-137197](https://avd.aquasec.com/nvd/cve-2026-137197) | 🟠 **HIGH** | `cross-spawn` | 7.1.1, 6.0.8 | cross-spawn: cross-spawn: arbitrary command execution via improper argument escaping on Windows |
| [CVE-2026-137197](https://avd.aquasec.com/nvd/cve-2026-137197) | 🟠 **HIGH** | `cross-spawn` | 7.1.1, 6.0.8 | cross-spawn: cross-spawn: arbitrary command execution via improper argument escaping on Windows |
| [CVE-2026-137198](https://avd.aquasec.com/nvd/cve-2026-137198) | 🟠 **HIGH** | `cross-spawn` | 7.1.0, 6.0.7 | cross-spawn: cross-spawn: Command argument injection via improper backslash escaping |
| [CVE-2026-137198](https://avd.aquasec.com/nvd/cve-2026-137198) | 🟠 **HIGH** | `cross-spawn` | 7.1.0, 6.0.7 | cross-spawn: cross-spawn: Command argument injection via improper backslash escaping |
| [CVE-2026-141399](https://avd.aquasec.com/nvd/cve-2026-141399) | 🟡 **MEDIUM** | `css-what` | 8.1.0 | css-what is a CSS selector parser. From 3.0.0 until 8.1.0, application ... |
| [CVE-2026-141400](https://avd.aquasec.com/nvd/cve-2026-141400) | 🟡 **MEDIUM** | `css-what` | 8.1.0 | css-what is a CSS selector parser. From 2.0.0 until 8.1.0, application ... |
| [CVE-2026-141401](https://avd.aquasec.com/nvd/cve-2026-141401) | 🟡 **MEDIUM** | `css-what` | 8.1.0 | css-what is a CSS selector parser. From 3.0.0 until 8.1.0, application ... |
| [CVE-2026-144292](https://avd.aquasec.com/nvd/cve-2026-144292) | 🟠 **HIGH** | `dompurify` | 3.5.0 | DOMPurify is a DOM-only cross-site scripting sanitizer for HTML, MathM ... |
| [CVE-2026-140391](https://avd.aquasec.com/nvd/cve-2026-140391) | 🟡 **MEDIUM** | `dompurify` | 3.4.18 | DOMPurify before 3.4.18 contains a SAFE_FOR_TEMPLATES bypass that allo ... |
| [CVE-2026-145164](https://avd.aquasec.com/nvd/cve-2026-145164) | 🟠 **HIGH** | `domutils` | 4.1.0 | domutils 2.8.0 before 4.1.0 contains a memory exhaustion vulnerability ... |
| [CVE-2026-145165](https://avd.aquasec.com/nvd/cve-2026-145165) | 🟠 **HIGH** | `domutils` | 4.1.0 | domutils 1.3.0 before 4.1.0 contains an inefficient algorithm in remov ... |
| [CVE-2026-145158](https://avd.aquasec.com/nvd/cve-2026-145158) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 1.5.0 before 4.1.0 contains a denial of service vulnerability ... |
| [CVE-2026-145166](https://avd.aquasec.com/nvd/cve-2026-145166) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 1.0.0 before 4.1.0 contains an uncontrolled recursion vulnera ... |
| [CVE-2026-145167](https://avd.aquasec.com/nvd/cve-2026-145167) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 1.1.0 before 4.1.0 contains an uncontrolled recursion vulnera ... |
| [CVE-2026-145168](https://avd.aquasec.com/nvd/cve-2026-145168) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 3.1.0 before 4.1.0 contains a quadratic-time denial of servic ... |
| [CVE-2026-145164](https://avd.aquasec.com/nvd/cve-2026-145164) | 🟠 **HIGH** | `domutils` | 4.1.0 | domutils 2.8.0 before 4.1.0 contains a memory exhaustion vulnerability ... |
| [CVE-2026-145165](https://avd.aquasec.com/nvd/cve-2026-145165) | 🟠 **HIGH** | `domutils` | 4.1.0 | domutils 1.3.0 before 4.1.0 contains an inefficient algorithm in remov ... |
| [CVE-2026-145158](https://avd.aquasec.com/nvd/cve-2026-145158) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 1.5.0 before 4.1.0 contains a denial of service vulnerability ... |
| [CVE-2026-145166](https://avd.aquasec.com/nvd/cve-2026-145166) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 1.0.0 before 4.1.0 contains an uncontrolled recursion vulnera ... |
| [CVE-2026-145167](https://avd.aquasec.com/nvd/cve-2026-145167) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 1.1.0 before 4.1.0 contains an uncontrolled recursion vulnera ... |
| [CVE-2026-145168](https://avd.aquasec.com/nvd/cve-2026-145168) | 🟡 **MEDIUM** | `domutils` | 4.1.0 | domutils 3.1.0 before 4.1.0 contains a quadratic-time denial of servic ... |
| [CVE-2026-102673](https://avd.aquasec.com/nvd/cve-2026-102673) | 🟠 **HIGH** | `electron` | 41.10.4, 42.5.2, 43.0.0 | electron: Electron: Sandbox bypass via popups opened from sandboxed iframes |
| [CVE-2026-102674](https://avd.aquasec.com/nvd/cve-2026-102674) | 🟠 **HIGH** | `electron` | 41.10.6, 42.9.2, 43.4.1, 44.0.0-beta.5 | electron: Electron: Sandbox bypass via popup window creation |
| [CVE-2026-102675](https://avd.aquasec.com/nvd/cve-2026-102675) | 🟠 **HIGH** | `electron` | 41.10.6, 42.9.2, 43.4.1, 44.0.0-beta.5 | electron: Electron: Cross-origin information disclosure via improper CORS enforcement in custom protocol handlers |
| [CVE-2026-102676](https://avd.aquasec.com/nvd/cve-2026-102676) | 🟠 **HIGH** | `electron` | 41.10.6, 42.9.2, 43.4.1, 44.0.0-beta.5 | electron: electron: Privilege escalation via unauthorized Node.js integration in web workers |
| [CVE-2026-115570](https://avd.aquasec.com/nvd/cve-2026-115570) | 🟠 **HIGH** | `electron` | 45.0.0-beta.6, 44.9.1, 43.8.1, 42.11.16 | electron: Electron: TLS server impersonation via compromised intermediate certificates |
| [CVE-2026-113796](https://avd.aquasec.com/nvd/cve-2026-113796) | 🟡 **MEDIUM** | `electron` | 45.0.0-alpha.6, 44.3.0, 43.7.0, 42.11.3 | electron: electron: SameSite cookie bypass via incorrect navigation initiator handling |
| [CVE-2026-113798](https://avd.aquasec.com/nvd/cve-2026-113798) | 🟡 **MEDIUM** | `electron` | 45.0.0-alpha.13, 44.5.0, 43.7.6, 42.11.9 | electron: Electron: Unauthorized pointer lock permission grant via cross-origin iframes |
| [CVE-2026-113800](https://avd.aquasec.com/nvd/cve-2026-113800) | 🟡 **MEDIUM** | `electron` | 45.0.0-alpha.5, 44.3.0, 43.7.0, 42.11.3 | electron: electron: Unauthorized device access via incorrect frame origin validation |
| [CVE-2026-114121](https://avd.aquasec.com/nvd/cve-2026-114121) | 🟡 **MEDIUM** | `electron` | 42.11.3, 43.7.0, 44.3.0, 45.0.0-alpha.5 | electron: Electron: Unauthorized application launch via external protocol URL misattribution |
| [CVE-2026-144776](https://avd.aquasec.com/nvd/cve-2026-144776) | 🟠 **HIGH** | `es-toolkit` | 1.53.1 | es-toolkit: es-toolkit: Code injection via crafted string template input |
| [CVE-2026-75899](https://avd.aquasec.com/nvd/cve-2026-75899) | 🟠 **HIGH** | `fast-uri` | 2.4.5, 3.1.6, 4.1.3 | fast-uri: fast-uri: Server-Side Request Forgery via repeated hostname percent-decoding |
| [CVE-2026-75931](https://avd.aquasec.com/nvd/cve-2026-75931) | 🟠 **HIGH** | `fast-uri` | 2.4.5, 3.1.6, 4.1.3 | fast-uri: fast-uri: Host confusion via skipped IDN canonicalization |
| [CVE-2026-75975](https://avd.aquasec.com/nvd/cve-2026-75975) | 🟠 **HIGH** | `fast-uri` | 2.4.5, 3.1.6, 4.1.3 | fast-uri: fast-uri: Server-side request forgery via malformed IPv6 normalization |
| [CVE-2026-76172](https://avd.aquasec.com/nvd/cve-2026-76172) | 🟠 **HIGH** | `fast-uri` | 2.4.5, 3.1.6, 4.1.3 | fast-uri: fast-uri: URI parsing flaw enables server-side request forgery and redirects |
| [CVE-2026-84292](https://avd.aquasec.com/nvd/cve-2026-84292) | 🟠 **HIGH** | `fast-uri` | 2.4.6, 3.1.7, 4.1.4 | fast-uri: fast-uri: Authority Injection via Unvalidated Port Serialization |
| [CVE-2026-110180](https://avd.aquasec.com/nvd/cve-2026-110180) | 🟡 **MEDIUM** | `fast-uri` | 2.4.8, 3.1.9, 4.2.3 | fast-uri: fast-uri: Security policy bypass via improper host canonicalization |
| [CVE-2026-110306](https://avd.aquasec.com/nvd/cve-2026-110306) | 🟡 **MEDIUM** | `fast-uri` | 2.4.8, 3.1.9, 4.2.3 | fast-uri: fast-uri: Cross-Site Scripting via improper URI scheme decoding |
| [CVE-2026-86472](https://avd.aquasec.com/nvd/cve-2026-86472) | 🟡 **MEDIUM** | `fast-uri` | 2.4.7, 3.1.8, 4.1.5 | fast-uri: fast-uri: Security bypass due to inconsistent host case normalization |
| [CVE-2026-110180](https://avd.aquasec.com/nvd/cve-2026-110180) | 🟡 **MEDIUM** | `fast-uri` | 2.4.8, 3.1.9, 4.2.3 | fast-uri: fast-uri: Security policy bypass via improper host canonicalization |
| [CVE-2026-110306](https://avd.aquasec.com/nvd/cve-2026-110306) | 🟡 **MEDIUM** | `fast-uri` | 2.4.8, 3.1.9, 4.2.3 | fast-uri: fast-uri: Cross-Site Scripting via improper URI scheme decoding |
| [CVE-2026-141469](https://avd.aquasec.com/nvd/cve-2026-141469) | 🟡 **MEDIUM** | `fast-xml-parser` | 5.12.1 | fast-xml-parser allows users to process XML from JS object without C/C ... |
| [CVE-2026-111755](https://avd.aquasec.com/nvd/cve-2026-111755) | 🟠 **HIGH** | `follow-redirects` | 1.16.1 | follow-redirects: follow-redirects: Information disclosure via improper regular expression escaping in sensitive header filtering |
| [CVE-2026-111756](https://avd.aquasec.com/nvd/cve-2026-111756) | 🟠 **HIGH** | `follow-redirects` | 1.16.1 | follow-redirects: follow-redirects: Information disclosure via array-formatted headers during cross-origin redirects |
| [CVE-2026-116689](https://avd.aquasec.com/nvd/cve-2026-116689) | 🟠 **HIGH** | `follow-redirects` | 1.16.2 | follow-redirects: follow-redirects: Information disclosure via cross-origin redirects |
| [CVE-2026-118773](https://avd.aquasec.com/nvd/cve-2026-118773) | 🟡 **MEDIUM** | `glob` | 14.0.2, 13.0.7 | glob: glob: Denial of Service (DoS) via incomplete traversal cancellation |
| [CVE-2026-118773](https://avd.aquasec.com/nvd/cve-2026-118773) | 🟡 **MEDIUM** | `glob` | 14.0.2, 13.0.7 | glob: glob: Denial of Service (DoS) via incomplete traversal cancellation |
| [CVE-2026-118773](https://avd.aquasec.com/nvd/cve-2026-118773) | 🟡 **MEDIUM** | `glob` | 14.0.2, 13.0.7 | glob: glob: Denial of Service (DoS) via incomplete traversal cancellation |
| [CVE-2026-118773](https://avd.aquasec.com/nvd/cve-2026-118773) | 🟡 **MEDIUM** | `glob` | 14.0.2, 13.0.7 | glob: glob: Denial of Service (DoS) via incomplete traversal cancellation |
| [CVE-2026-137196](https://avd.aquasec.com/nvd/cve-2026-137196) | 🟡 **MEDIUM** | `glob` | 14.0.6 | Glob matches files using patterns the shell uses. From 13.0.5 until 14 ... |
| [CVE-2026-137196](https://avd.aquasec.com/nvd/cve-2026-137196) | 🟡 **MEDIUM** | `glob` | 14.0.6 | Glob matches files using patterns the shell uses. From 13.0.5 until 14 ... |
| [CVE-2026-137196](https://avd.aquasec.com/nvd/cve-2026-137196) | 🟡 **MEDIUM** | `glob` | 14.0.6 | Glob matches files using patterns the shell uses. From 13.0.5 until 14 ... |
| [CVE-2026-137196](https://avd.aquasec.com/nvd/cve-2026-137196) | 🟡 **MEDIUM** | `glob` | 14.0.6 | Glob matches files using patterns the shell uses. From 13.0.5 until 14 ... |
| [CVE-2026-162270](https://avd.aquasec.com/nvd/cve-2026-162270) | 🟡 **MEDIUM** | `glob` | 15.0.5 | glob: glob: Incorrect directory enumeration via unescaped special characters in directory names |
| [CVE-2026-162270](https://avd.aquasec.com/nvd/cve-2026-162270) | 🟡 **MEDIUM** | `glob` | 15.0.5 | glob: glob: Incorrect directory enumeration via unescaped special characters in directory names |
| [CVE-2026-162270](https://avd.aquasec.com/nvd/cve-2026-162270) | 🟡 **MEDIUM** | `glob` | 15.0.5 | glob: glob: Incorrect directory enumeration via unescaped special characters in directory names |
| [CVE-2026-162270](https://avd.aquasec.com/nvd/cve-2026-162270) | 🟡 **MEDIUM** | `glob` | 15.0.5 | glob: glob: Incorrect directory enumeration via unescaped special characters in directory names |
| [CVE-2026-111757](https://avd.aquasec.com/nvd/cve-2026-111757) | 🟡 **MEDIUM** | `hono` | 4.13.11 | hono: hono: Information disclosure via malformed percent-encoded paths in serveStatic |
| [CVE-2026-126355](https://avd.aquasec.com/nvd/cve-2026-126355) | 🟡 **MEDIUM** | `hono` | 4.13.16 | hono: hono: Cross-Site Request Forgery protection bypass via hyperlink auditing ping requests |
| [CVE-2026-126356](https://avd.aquasec.com/nvd/cve-2026-126356) | 🟡 **MEDIUM** | `hono` | 4.13.16 | hono: Hono: Form validation bypass via crafted Content-Type header |
| [CVE-2026-126357](https://avd.aquasec.com/nvd/cve-2026-126357) | 🟡 **MEDIUM** | `hono` | 4.13.16 | hono: Hono: Authorization bypass via improper path forwarding in mounted routes |
| [CVE-2026-126358](https://avd.aquasec.com/nvd/cve-2026-126358) | 🟡 **MEDIUM** | `hono` | 4.13.16 | hono: hono: Authorization bypass via wildcard middleware omission in RegExpRouter |
| [CVE-2026-93750](https://avd.aquasec.com/nvd/cve-2026-93750) | 🟠 **HIGH** | `http-cache-semantics` | 4.3.0 | http-cache-semantics: http-cache-semantics: Information disclosure via improper Vary header wildcard validation |
| [CVE-2026-93750](https://avd.aquasec.com/nvd/cve-2026-93750) | 🟠 **HIGH** | `http-cache-semantics` | 4.3.0 | http-cache-semantics: http-cache-semantics: Information disclosure via improper Vary header wildcard validation |
| [CVE-2026-93750](https://avd.aquasec.com/nvd/cve-2026-93750) | 🟠 **HIGH** | `http-cache-semantics` | 4.3.0 | http-cache-semantics: http-cache-semantics: Information disclosure via improper Vary header wildcard validation |
| [CVE-2026-93750](https://avd.aquasec.com/nvd/cve-2026-93750) | 🟠 **HIGH** | `http-cache-semantics` | 4.3.0 | http-cache-semantics: http-cache-semantics: Information disclosure via improper Vary header wildcard validation |
| [CVE-2026-69192](https://avd.aquasec.com/nvd/cve-2026-69192) | 🟠 **HIGH** | `ip-address` | 10.3.1 | ip-address: ip-address: Inconsistent IP address parsing leads to Server-Side Request Forgery (SSRF) and trust-boundary bypass |
| [CVE-2026-101910](https://avd.aquasec.com/nvd/cve-2026-101910) | 🟡 **MEDIUM** | `ip-address` | 10.5.1 | ip-address: ip-address: Security boundary bypass via unclassified NAT64 local-use address range |
| [CVE-2026-101911](https://avd.aquasec.com/nvd/cve-2026-101911) | 🟡 **MEDIUM** | `ip-address` | 10.7.1 | ip-address: ip-address: Denial of Service via unbounded IPv6 address parsing |
| [CVE-2026-101912](https://avd.aquasec.com/nvd/cve-2026-101912) | 🟡 **MEDIUM** | `ip-address` | 10.7.1 | ip-address: ip-address: Access control bypass via cross-family subnet comparison |
| [CVE-2026-101913](https://avd.aquasec.com/nvd/cve-2026-101913) | 🟡 **MEDIUM** | `ip-address` | 10.5.1 | ip-address: ip-address: Security bypass via incomplete IPv6 link-local address validation |
| [CVE-2026-111997](https://avd.aquasec.com/nvd/cve-2026-111997) | 🟡 **MEDIUM** | `ip-address` | 10.7.4 | ip-address: ip-address: Denial of Service via excessive percent characters in IPv6 address input |
| [CVE-2026-54272](https://avd.aquasec.com/nvd/cve-2026-54272) | 🟡 **MEDIUM** | `ip-address` | 10.2.1 | ip-address: ip-address: Server-Side Request Forgery via IPv4-mapped/NAT64 IPv6 address misclassification |
| [CVE-2026-69198](https://avd.aquasec.com/nvd/cve-2026-69198) | 🟡 **MEDIUM** | `ip-address` | 10.2.2 | ip-address: ip-address: Server-Side Request Forgery (SSRF) and trust-boundary bypass |
| [CVE-2026-101910](https://avd.aquasec.com/nvd/cve-2026-101910) | 🟡 **MEDIUM** | `ip-address` | 10.5.1 | ip-address: ip-address: Security boundary bypass via unclassified NAT64 local-use address range |
| [CVE-2026-101911](https://avd.aquasec.com/nvd/cve-2026-101911) | 🟡 **MEDIUM** | `ip-address` | 10.7.1 | ip-address: ip-address: Denial of Service via unbounded IPv6 address parsing |
| [CVE-2026-101912](https://avd.aquasec.com/nvd/cve-2026-101912) | 🟡 **MEDIUM** | `ip-address` | 10.7.1 | ip-address: ip-address: Access control bypass via cross-family subnet comparison |
| [CVE-2026-101913](https://avd.aquasec.com/nvd/cve-2026-101913) | 🟡 **MEDIUM** | `ip-address` | 10.5.1 | ip-address: ip-address: Security bypass via incomplete IPv6 link-local address validation |
| [CVE-2026-111997](https://avd.aquasec.com/nvd/cve-2026-111997) | 🟡 **MEDIUM** | `ip-address` | 10.7.4 | ip-address: ip-address: Denial of Service via excessive percent characters in IPv6 address input |
| [CVE-2026-101910](https://avd.aquasec.com/nvd/cve-2026-101910) | 🟡 **MEDIUM** | `ip-address` | 10.5.1 | ip-address: ip-address: Security boundary bypass via unclassified NAT64 local-use address range |
| [CVE-2026-101911](https://avd.aquasec.com/nvd/cve-2026-101911) | 🟡 **MEDIUM** | `ip-address` | 10.7.1 | ip-address: ip-address: Denial of Service via unbounded IPv6 address parsing |
| [CVE-2026-101912](https://avd.aquasec.com/nvd/cve-2026-101912) | 🟡 **MEDIUM** | `ip-address` | 10.7.1 | ip-address: ip-address: Access control bypass via cross-family subnet comparison |
| [CVE-2026-101913](https://avd.aquasec.com/nvd/cve-2026-101913) | 🟡 **MEDIUM** | `ip-address` | 10.5.1 | ip-address: ip-address: Security bypass via incomplete IPv6 link-local address validation |
| [CVE-2026-111997](https://avd.aquasec.com/nvd/cve-2026-111997) | 🟡 **MEDIUM** | `ip-address` | 10.7.4 | ip-address: ip-address: Denial of Service via excessive percent characters in IPv6 address input |
| [CVE-2026-111997](https://avd.aquasec.com/nvd/cve-2026-111997) | 🟡 **MEDIUM** | `ip-address` | 10.7.4 | ip-address: ip-address: Denial of Service via excessive percent characters in IPv6 address input |
| [CVE-2026-118772](https://avd.aquasec.com/nvd/cve-2026-118772) | 🟠 **HIGH** | `joi` | 17.13.9, 18.3.1 | joi: joi: Denial of Service via inefficient regular expression in email validation |
| [CVE-2026-162278](https://avd.aquasec.com/nvd/cve-2026-162278) | 🟠 **HIGH** | `js-yaml` | 3.15.3, 4.3.3 | js-yaml is a JavaScript YAML parser and dumper. From 3.0.0 until 3.15. ... |
| [CVE-2026-84375](https://avd.aquasec.com/nvd/cve-2026-84375) | 🟠 **HIGH** | `js-yaml` | 4.3.2, 3.15.2 | js-yaml: js-yaml: Denial of Service vulnerability in YAML parsing |
| [CVE-2026-162278](https://avd.aquasec.com/nvd/cve-2026-162278) | 🟠 **HIGH** | `js-yaml` | 3.15.3, 4.3.3 | js-yaml is a JavaScript YAML parser and dumper. From 3.0.0 until 3.15. ... |
| [CVE-2026-111758](https://avd.aquasec.com/nvd/cve-2026-111758) | 🟠 **HIGH** | `markdown-it` | 14.3.3, 15.0.3 | markdown-it: markdown-it: Denial of Service via unclosed link reference definitions |
| [CVE-2026-118764](https://avd.aquasec.com/nvd/cve-2026-118764) | 🟡 **MEDIUM** | `minimatch` | 11.0.1 | minimatch: minimatch: Denial of Service via crafted glob pattern expansion |
| [CVE-2026-140006](https://avd.aquasec.com/nvd/cve-2026-140006) | 🟡 **MEDIUM** | `minimatch` | 11.0.8 | minimatch is a minimal matching utility for converting glob expression ... |
| [CVE-2026-118764](https://avd.aquasec.com/nvd/cve-2026-118764) | 🟡 **MEDIUM** | `minimatch` | 11.0.1 | minimatch: minimatch: Denial of Service via crafted glob pattern expansion |
| [CVE-2026-118764](https://avd.aquasec.com/nvd/cve-2026-118764) | 🟡 **MEDIUM** | `minimatch` | 11.0.1 | minimatch: minimatch: Denial of Service via crafted glob pattern expansion |
| [CVE-2026-118764](https://avd.aquasec.com/nvd/cve-2026-118764) | 🟡 **MEDIUM** | `minimatch` | 11.0.1 | minimatch: minimatch: Denial of Service via crafted glob pattern expansion |
| [CVE-2026-140006](https://avd.aquasec.com/nvd/cve-2026-140006) | 🟡 **MEDIUM** | `minimatch` | 11.0.8 | minimatch is a minimal matching utility for converting glob expression ... |
| [CVE-2026-140006](https://avd.aquasec.com/nvd/cve-2026-140006) | 🟡 **MEDIUM** | `minimatch` | 11.0.8 | minimatch is a minimal matching utility for converting glob expression ... |
| [CVE-2026-140006](https://avd.aquasec.com/nvd/cve-2026-140006) | 🟡 **MEDIUM** | `minimatch` | 11.0.8 | minimatch is a minimal matching utility for converting glob expression ... |
| [CVE-2026-118764](https://avd.aquasec.com/nvd/cve-2026-118764) | 🟡 **MEDIUM** | `minimatch` | 11.0.1 | minimatch: minimatch: Denial of Service via crafted glob pattern expansion |
| [CVE-2026-140006](https://avd.aquasec.com/nvd/cve-2026-140006) | 🟡 **MEDIUM** | `minimatch` | 11.0.8 | minimatch is a minimal matching utility for converting glob expression ... |
| [CVE-2026-118764](https://avd.aquasec.com/nvd/cve-2026-118764) | 🟡 **MEDIUM** | `minimatch` | 11.0.1 | minimatch: minimatch: Denial of Service via crafted glob pattern expansion |
| [CVE-2026-140006](https://avd.aquasec.com/nvd/cve-2026-140006) | 🟡 **MEDIUM** | `minimatch` | 11.0.8 | minimatch is a minimal matching utility for converting glob expression ... |
| [CVE-2026-107387](https://avd.aquasec.com/nvd/cve-2026-107387) | 🟡 **MEDIUM** | `music-metadata` | 11.16.0 | music-metadata: Uncontrolled memory allocation in APEv2 parser |
| [CVE-2026-107388](https://avd.aquasec.com/nvd/cve-2026-107388) | 🟡 **MEDIUM** | `music-metadata` | 11.16.0 | music-metadata: ID3v2 tag size not validated before allocation, causing memory exhaustion DoS |
| [CVE-2026-107389](https://avd.aquasec.com/nvd/cve-2026-107389) | 🟡 **MEDIUM** | `music-metadata` | 11.16.0 | music-metadata: EBML parser trusts element lengths, allowing memory exhaustion or process abort |
| [CVE-2026-107391](https://avd.aquasec.com/nvd/cve-2026-107391) | 🟡 **MEDIUM** | `music-metadata` | 11.16.0 | music-metadata: MP4 stsd sample-entry size==0 causes a synchronous infinite loop (DoS) — unreleased regression on master |
| [GHSA-4ffr-jq9g-5ffx](https://github.com/advisories/GHSA-4ffr-jq9g-5ffx) | 🟡 **MEDIUM** | `nodemailer` | 10.0.13 | Nodemailer: Quadratic backtracking in SMTP AUTH mechanism detection regexes allows pre-auth remote denial of service |
| [GHSA-85x2-q946-cp5h](https://github.com/advisories/GHSA-85x2-q946-cp5h) | 🟡 **MEDIUM** | `nodemailer` | 10.1.4 | Nodemailer: A ">" inside a quoted local part ends an angle-addr early in addressparser, delivering to a domain the header does not name |
| [GHSA-8c8m-p3m8-cjg8](https://github.com/advisories/GHSA-8c8m-p3m8-cjg8) | 🟡 **MEDIUM** | `nodemailer` | 10.1.4 | Nodemailer: A nested comment ends early in addressparser, releasing the rest of the comment as a recipient |
| [GHSA-g73g-hqqh-jr95](https://github.com/advisories/GHSA-g73g-hqqh-jr95) | 🟡 **MEDIUM** | `nodemailer` | 10.0.13 | Nodemailer: RFC 5322 comment inside an angle-bracket address is never stripped |
| [GHSA-m943-m63m-w62w](https://github.com/advisories/GHSA-m943-m63m-w62w) | 🟡 **MEDIUM** | `nodemailer` | 10.1.4 | Nodemailer: A ";" inside a quoted string or comment ends an address group early in addressparser, turning display text into a recipient |
| [CVE-2026-133245](https://avd.aquasec.com/nvd/cve-2026-133245) | 🟠 **HIGH** | `parse5` | 8.1.1 | parse5: parse5: Denial of Service via malformed Unicode surrogate input |
| [CVE-2026-133245](https://avd.aquasec.com/nvd/cve-2026-133245) | 🟠 **HIGH** | `parse5` | 8.1.1 | parse5: parse5: Denial of Service via malformed Unicode surrogate input |
| [CVE-2026-104844](https://avd.aquasec.com/nvd/cve-2026-104844) | 🟡 **MEDIUM** | `postcss-selector-parser` | 7.1.6, 6.1.5 | postcss-selector-parser: postcss-selector-parser: Denial of Service via crafted CSS selectors |
| [CVE-2026-104844](https://avd.aquasec.com/nvd/cve-2026-104844) | 🟡 **MEDIUM** | `postcss-selector-parser` | 7.1.6, 6.1.5 | postcss-selector-parser: postcss-selector-parser: Denial of Service via crafted CSS selectors |
| [CVE-2026-144684](https://avd.aquasec.com/nvd/cve-2026-144684) | 🟡 **MEDIUM** | `postcss-selector-parser` | 6.1.6, 7.1.8 | postcss-selector-parser: Quadratic complexity in selector parsing allows CPU exhaustion |
| [CVE-2026-144684](https://avd.aquasec.com/nvd/cve-2026-144684) | 🟡 **MEDIUM** | `postcss-selector-parser` | 6.1.6, 7.1.8 | postcss-selector-parser: Quadratic complexity in selector parsing allows CPU exhaustion |
| [CVE-2026-144684](https://avd.aquasec.com/nvd/cve-2026-144684) | 🟡 **MEDIUM** | `postcss-selector-parser` | 6.1.6, 7.1.8 | postcss-selector-parser: Quadratic complexity in selector parsing allows CPU exhaustion |
| [CVE-2026-110816](https://avd.aquasec.com/nvd/cve-2026-110816) | 🟡 **MEDIUM** | `qs` | 6.16.1 | qs: qs: Denial of Service via unhandled exception during array serialization |
| [CVE-2026-116795](https://avd.aquasec.com/nvd/cve-2026-116795) | 🟠 **HIGH** | `re2js` | 2.8.7 | re2js: re2js: Denial of service via repeated regular expression matching with lookbehinds |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [CVE-2026-137201](https://avd.aquasec.com/nvd/cve-2026-137201) | 🟡 **MEDIUM** | `semver` | 5.7.3, 6.3.2, 7.8.6 | node-semver is the semver parser for node. Prior to versions 5.7.3, 6. ... |
| [GHSA-r4xh-jqrq-34v2](https://github.com/advisories/GHSA-r4xh-jqrq-34v2) | 🟡 **MEDIUM** | `smol-toml` | 1.9.0 | smol-toml: Quadratic-time parse() from parseKey rescanning to end of document on each key line |
| [CVE-2026-140118](https://avd.aquasec.com/nvd/cve-2026-140118) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140119](https://avd.aquasec.com/nvd/cve-2026-140119) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140229](https://avd.aquasec.com/nvd/cve-2026-140229) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via unbounded memory allocation during archive decompression |
| [CVE-2026-140230](https://avd.aquasec.com/nvd/cve-2026-140230) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via deeply nested symbolic link path |
| [CVE-2026-140231](https://avd.aquasec.com/nvd/cve-2026-140231) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140234](https://avd.aquasec.com/nvd/cve-2026-140234) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via improper NUL byte handling in archive names |
| [CVE-2026-140235](https://avd.aquasec.com/nvd/cve-2026-140235) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.0 ... |
| [CVE-2026-140236](https://avd.aquasec.com/nvd/cve-2026-140236) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140238](https://avd.aquasec.com/nvd/cve-2026-140238) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140239](https://avd.aquasec.com/nvd/cve-2026-140239) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Arbitrary file read or write via improper PAX header linkpath validation |
| [CVE-2026-140240](https://avd.aquasec.com/nvd/cve-2026-140240) | 🟠 **HIGH** | `tar` | 8.0.2 | tar: node-tar: Denial of Service via crafted archive path handling |
| [CVE-2026-140242](https://avd.aquasec.com/nvd/cve-2026-140242) | 🟠 **HIGH** | `tar` | 7.5.24 | tar: node-tar: Denial of Service via non-finite PAX header size |
| [CVE-2026-140244](https://avd.aquasec.com/nvd/cve-2026-140244) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Information disclosure via improper symbolic link path resolution |
| [CVE-2026-140245](https://avd.aquasec.com/nvd/cve-2026-140245) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140246](https://avd.aquasec.com/nvd/cve-2026-140246) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140247](https://avd.aquasec.com/nvd/cve-2026-140247) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140249](https://avd.aquasec.com/nvd/cve-2026-140249) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140250](https://avd.aquasec.com/nvd/cve-2026-140250) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Unauthorized file access via improper chained symlink validation |
| [CVE-2026-73566](https://avd.aquasec.com/nvd/cve-2026-73566) | 🟠 **HIGH** | `tar` | 7.5.21 | tar: node-tar: Denial of Service via crafted long-path tar archive |
| [CVE-2026-140237](https://avd.aquasec.com/nvd/cve-2026-140237) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-161993](https://avd.aquasec.com/nvd/cve-2026-161993) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 4.4.1 ... |
| [CVE-2026-162093](https://avd.aquasec.com/nvd/cve-2026-162093) | 🟡 **MEDIUM** | `tar` | 8.1.4 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-162097](https://avd.aquasec.com/nvd/cve-2026-162097) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162099](https://avd.aquasec.com/nvd/cve-2026-162099) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162100](https://avd.aquasec.com/nvd/cve-2026-162100) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162101](https://avd.aquasec.com/nvd/cve-2026-162101) | 🟡 **MEDIUM** | `tar` | 8.0.4 | tar: node-tar: Arbitrary file overwrite via improper PAX header handling |
| [CVE-2026-162102](https://avd.aquasec.com/nvd/cve-2026-162102) | 🟡 **MEDIUM** | `tar` | 8.0.3 | tar: node-tar: Unintended file extraction via malformed archive header parsing |
| [CVE-2026-140118](https://avd.aquasec.com/nvd/cve-2026-140118) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140119](https://avd.aquasec.com/nvd/cve-2026-140119) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140229](https://avd.aquasec.com/nvd/cve-2026-140229) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via unbounded memory allocation during archive decompression |
| [CVE-2026-140230](https://avd.aquasec.com/nvd/cve-2026-140230) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via deeply nested symbolic link path |
| [CVE-2026-140231](https://avd.aquasec.com/nvd/cve-2026-140231) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140234](https://avd.aquasec.com/nvd/cve-2026-140234) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via improper NUL byte handling in archive names |
| [CVE-2026-140235](https://avd.aquasec.com/nvd/cve-2026-140235) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.0 ... |
| [CVE-2026-140236](https://avd.aquasec.com/nvd/cve-2026-140236) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140238](https://avd.aquasec.com/nvd/cve-2026-140238) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140239](https://avd.aquasec.com/nvd/cve-2026-140239) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Arbitrary file read or write via improper PAX header linkpath validation |
| [CVE-2026-140240](https://avd.aquasec.com/nvd/cve-2026-140240) | 🟠 **HIGH** | `tar` | 8.0.2 | tar: node-tar: Denial of Service via crafted archive path handling |
| [CVE-2026-140242](https://avd.aquasec.com/nvd/cve-2026-140242) | 🟠 **HIGH** | `tar` | 7.5.24 | tar: node-tar: Denial of Service via non-finite PAX header size |
| [CVE-2026-140244](https://avd.aquasec.com/nvd/cve-2026-140244) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Information disclosure via improper symbolic link path resolution |
| [CVE-2026-140245](https://avd.aquasec.com/nvd/cve-2026-140245) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140246](https://avd.aquasec.com/nvd/cve-2026-140246) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140247](https://avd.aquasec.com/nvd/cve-2026-140247) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140249](https://avd.aquasec.com/nvd/cve-2026-140249) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140250](https://avd.aquasec.com/nvd/cve-2026-140250) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Unauthorized file access via improper chained symlink validation |
| [CVE-2026-140237](https://avd.aquasec.com/nvd/cve-2026-140237) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-161993](https://avd.aquasec.com/nvd/cve-2026-161993) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 4.4.1 ... |
| [CVE-2026-162093](https://avd.aquasec.com/nvd/cve-2026-162093) | 🟡 **MEDIUM** | `tar` | 8.1.4 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-162097](https://avd.aquasec.com/nvd/cve-2026-162097) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162099](https://avd.aquasec.com/nvd/cve-2026-162099) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162100](https://avd.aquasec.com/nvd/cve-2026-162100) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162101](https://avd.aquasec.com/nvd/cve-2026-162101) | 🟡 **MEDIUM** | `tar` | 8.0.4 | tar: node-tar: Arbitrary file overwrite via improper PAX header handling |
| [CVE-2026-162102](https://avd.aquasec.com/nvd/cve-2026-162102) | 🟡 **MEDIUM** | `tar` | 8.0.3 | tar: node-tar: Unintended file extraction via malformed archive header parsing |
| [CVE-2026-140118](https://avd.aquasec.com/nvd/cve-2026-140118) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140118](https://avd.aquasec.com/nvd/cve-2026-140118) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140118](https://avd.aquasec.com/nvd/cve-2026-140118) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140119](https://avd.aquasec.com/nvd/cve-2026-140119) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140119](https://avd.aquasec.com/nvd/cve-2026-140119) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140119](https://avd.aquasec.com/nvd/cve-2026-140119) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140229](https://avd.aquasec.com/nvd/cve-2026-140229) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via unbounded memory allocation during archive decompression |
| [CVE-2026-140229](https://avd.aquasec.com/nvd/cve-2026-140229) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via unbounded memory allocation during archive decompression |
| [CVE-2026-140229](https://avd.aquasec.com/nvd/cve-2026-140229) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via unbounded memory allocation during archive decompression |
| [CVE-2026-140230](https://avd.aquasec.com/nvd/cve-2026-140230) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via deeply nested symbolic link path |
| [CVE-2026-140230](https://avd.aquasec.com/nvd/cve-2026-140230) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via deeply nested symbolic link path |
| [CVE-2026-140230](https://avd.aquasec.com/nvd/cve-2026-140230) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via deeply nested symbolic link path |
| [CVE-2026-140231](https://avd.aquasec.com/nvd/cve-2026-140231) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140231](https://avd.aquasec.com/nvd/cve-2026-140231) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140231](https://avd.aquasec.com/nvd/cve-2026-140231) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140234](https://avd.aquasec.com/nvd/cve-2026-140234) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via improper NUL byte handling in archive names |
| [CVE-2026-140234](https://avd.aquasec.com/nvd/cve-2026-140234) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via improper NUL byte handling in archive names |
| [CVE-2026-140234](https://avd.aquasec.com/nvd/cve-2026-140234) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Denial of Service via improper NUL byte handling in archive names |
| [CVE-2026-140235](https://avd.aquasec.com/nvd/cve-2026-140235) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.0 ... |
| [CVE-2026-140235](https://avd.aquasec.com/nvd/cve-2026-140235) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.0 ... |
| [CVE-2026-140235](https://avd.aquasec.com/nvd/cve-2026-140235) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.0 ... |
| [CVE-2026-140236](https://avd.aquasec.com/nvd/cve-2026-140236) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140236](https://avd.aquasec.com/nvd/cve-2026-140236) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140236](https://avd.aquasec.com/nvd/cve-2026-140236) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140238](https://avd.aquasec.com/nvd/cve-2026-140238) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140238](https://avd.aquasec.com/nvd/cve-2026-140238) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140238](https://avd.aquasec.com/nvd/cve-2026-140238) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140239](https://avd.aquasec.com/nvd/cve-2026-140239) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Arbitrary file read or write via improper PAX header linkpath validation |
| [CVE-2026-140239](https://avd.aquasec.com/nvd/cve-2026-140239) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Arbitrary file read or write via improper PAX header linkpath validation |
| [CVE-2026-140239](https://avd.aquasec.com/nvd/cve-2026-140239) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Arbitrary file read or write via improper PAX header linkpath validation |
| [CVE-2026-140240](https://avd.aquasec.com/nvd/cve-2026-140240) | 🟠 **HIGH** | `tar` | 8.0.2 | tar: node-tar: Denial of Service via crafted archive path handling |
| [CVE-2026-140240](https://avd.aquasec.com/nvd/cve-2026-140240) | 🟠 **HIGH** | `tar` | 8.0.2 | tar: node-tar: Denial of Service via crafted archive path handling |
| [CVE-2026-140240](https://avd.aquasec.com/nvd/cve-2026-140240) | 🟠 **HIGH** | `tar` | 8.0.2 | tar: node-tar: Denial of Service via crafted archive path handling |
| [CVE-2026-140241](https://avd.aquasec.com/nvd/cve-2026-140241) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140241](https://avd.aquasec.com/nvd/cve-2026-140241) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140241](https://avd.aquasec.com/nvd/cve-2026-140241) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140242](https://avd.aquasec.com/nvd/cve-2026-140242) | 🟠 **HIGH** | `tar` | 7.5.24 | tar: node-tar: Denial of Service via non-finite PAX header size |
| [CVE-2026-140242](https://avd.aquasec.com/nvd/cve-2026-140242) | 🟠 **HIGH** | `tar` | 7.5.24 | tar: node-tar: Denial of Service via non-finite PAX header size |
| [CVE-2026-140242](https://avd.aquasec.com/nvd/cve-2026-140242) | 🟠 **HIGH** | `tar` | 7.5.24 | tar: node-tar: Denial of Service via non-finite PAX header size |
| [CVE-2026-140244](https://avd.aquasec.com/nvd/cve-2026-140244) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Information disclosure via improper symbolic link path resolution |
| [CVE-2026-140244](https://avd.aquasec.com/nvd/cve-2026-140244) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Information disclosure via improper symbolic link path resolution |
| [CVE-2026-140244](https://avd.aquasec.com/nvd/cve-2026-140244) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Information disclosure via improper symbolic link path resolution |
| [CVE-2026-140245](https://avd.aquasec.com/nvd/cve-2026-140245) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140245](https://avd.aquasec.com/nvd/cve-2026-140245) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140245](https://avd.aquasec.com/nvd/cve-2026-140245) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140246](https://avd.aquasec.com/nvd/cve-2026-140246) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140246](https://avd.aquasec.com/nvd/cve-2026-140246) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140246](https://avd.aquasec.com/nvd/cve-2026-140246) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140247](https://avd.aquasec.com/nvd/cve-2026-140247) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140247](https://avd.aquasec.com/nvd/cve-2026-140247) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140247](https://avd.aquasec.com/nvd/cve-2026-140247) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-140248](https://avd.aquasec.com/nvd/cve-2026-140248) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140248](https://avd.aquasec.com/nvd/cve-2026-140248) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140248](https://avd.aquasec.com/nvd/cve-2026-140248) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140249](https://avd.aquasec.com/nvd/cve-2026-140249) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140249](https://avd.aquasec.com/nvd/cve-2026-140249) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140249](https://avd.aquasec.com/nvd/cve-2026-140249) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 ... |
| [CVE-2026-140250](https://avd.aquasec.com/nvd/cve-2026-140250) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Unauthorized file access via improper chained symlink validation |
| [CVE-2026-140250](https://avd.aquasec.com/nvd/cve-2026-140250) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Unauthorized file access via improper chained symlink validation |
| [CVE-2026-140250](https://avd.aquasec.com/nvd/cve-2026-140250) | 🟠 **HIGH** | `tar` | 8.0.0 | tar: node-tar: Unauthorized file access via improper chained symlink validation |
| [CVE-2026-140251](https://avd.aquasec.com/nvd/cve-2026-140251) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140251](https://avd.aquasec.com/nvd/cve-2026-140251) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140251](https://avd.aquasec.com/nvd/cve-2026-140251) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140252](https://avd.aquasec.com/nvd/cve-2026-140252) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140252](https://avd.aquasec.com/nvd/cve-2026-140252) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140252](https://avd.aquasec.com/nvd/cve-2026-140252) | 🟠 **HIGH** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.5.2 ... |
| [CVE-2026-140237](https://avd.aquasec.com/nvd/cve-2026-140237) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-140237](https://avd.aquasec.com/nvd/cve-2026-140237) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-140237](https://avd.aquasec.com/nvd/cve-2026-140237) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-161993](https://avd.aquasec.com/nvd/cve-2026-161993) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 4.4.1 ... |
| [CVE-2026-161993](https://avd.aquasec.com/nvd/cve-2026-161993) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 4.4.1 ... |
| [CVE-2026-161993](https://avd.aquasec.com/nvd/cve-2026-161993) | 🟡 **MEDIUM** | `tar` | 8.0.0 | node-tar is a tar archive manipulation library for Node.js. From 4.4.1 ... |
| [CVE-2026-162093](https://avd.aquasec.com/nvd/cve-2026-162093) | 🟡 **MEDIUM** | `tar` | 8.1.4 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-162093](https://avd.aquasec.com/nvd/cve-2026-162093) | 🟡 **MEDIUM** | `tar` | 8.1.4 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-162093](https://avd.aquasec.com/nvd/cve-2026-162093) | 🟡 **MEDIUM** | `tar` | 8.1.4 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 ... |
| [CVE-2026-162097](https://avd.aquasec.com/nvd/cve-2026-162097) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162097](https://avd.aquasec.com/nvd/cve-2026-162097) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162097](https://avd.aquasec.com/nvd/cve-2026-162097) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162099](https://avd.aquasec.com/nvd/cve-2026-162099) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162099](https://avd.aquasec.com/nvd/cve-2026-162099) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162099](https://avd.aquasec.com/nvd/cve-2026-162099) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162100](https://avd.aquasec.com/nvd/cve-2026-162100) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162100](https://avd.aquasec.com/nvd/cve-2026-162100) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162100](https://avd.aquasec.com/nvd/cve-2026-162100) | 🟡 **MEDIUM** | `tar` | 8.0.5 | node-tar is a tar archive manipulation library for Node.js. Prior to 8 ... |
| [CVE-2026-162101](https://avd.aquasec.com/nvd/cve-2026-162101) | 🟡 **MEDIUM** | `tar` | 8.0.4 | tar: node-tar: Arbitrary file overwrite via improper PAX header handling |
| [CVE-2026-162101](https://avd.aquasec.com/nvd/cve-2026-162101) | 🟡 **MEDIUM** | `tar` | 8.0.4 | tar: node-tar: Arbitrary file overwrite via improper PAX header handling |
| [CVE-2026-162101](https://avd.aquasec.com/nvd/cve-2026-162101) | 🟡 **MEDIUM** | `tar` | 8.0.4 | tar: node-tar: Arbitrary file overwrite via improper PAX header handling |
| [CVE-2026-162102](https://avd.aquasec.com/nvd/cve-2026-162102) | 🟡 **MEDIUM** | `tar` | 8.0.3 | tar: node-tar: Unintended file extraction via malformed archive header parsing |
| [CVE-2026-162102](https://avd.aquasec.com/nvd/cve-2026-162102) | 🟡 **MEDIUM** | `tar` | 8.0.3 | tar: node-tar: Unintended file extraction via malformed archive header parsing |
| [CVE-2026-162102](https://avd.aquasec.com/nvd/cve-2026-162102) | 🟡 **MEDIUM** | `tar` | 8.0.3 | tar: node-tar: Unintended file extraction via malformed archive header parsing |
| [CVE-2026-109383](https://avd.aquasec.com/nvd/cve-2026-109383) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Certificate validation bypass via dropped TLS options in Agent |
| [CVE-2026-109869](https://avd.aquasec.com/nvd/cve-2026-109869) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unhandled stream error on excessive content encodings |
| [CVE-2026-19534](https://avd.aquasec.com/nvd/cve-2026-19534) | 🟠 **HIGH** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unrequested WebSocket subprotocol |
| [CVE-2026-87018](https://avd.aquasec.com/nvd/cve-2026-87018) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via TLS renegotiation with mismatched certificate |
| [CVE-2026-109924](https://avd.aquasec.com/nvd/cve-2026-109924) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via memory exhaustion in EventSource client |
| [CVE-2026-109932](https://avd.aquasec.com/nvd/cve-2026-109932) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unbounded WebSocket PONG buffering |
| [CVE-2026-15157](https://avd.aquasec.com/nvd/cve-2026-15157) | 🟡 **MEDIUM** | `undici` | 6.28.0, 7.29.0, 8.9.0 | undici: undici: HTTP header injection via unvalidated blob-like body type property |
| [CVE-2026-16728](https://avd.aquasec.com/nvd/cve-2026-16728) | 🟡 **MEDIUM** | `undici` | 6.28.0, 7.29.0, 8.9.0 | undici: undici: Response desynchronization via retry interceptor with mismatched Content-Length |
| [CVE-2026-16729](https://avd.aquasec.com/nvd/cve-2026-16729) | 🟡 **MEDIUM** | `undici` | 6.28.0, 7.29.0, 8.9.0 | undici: Undici: Cookie attribute injection allows bypassing security protections |
| [CVE-2026-85024](https://avd.aquasec.com/nvd/cve-2026-85024) | 🟡 **MEDIUM** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unhandled error in WebSocket permessage-deflate decompression |
| [CVE-2026-109383](https://avd.aquasec.com/nvd/cve-2026-109383) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Certificate validation bypass via dropped TLS options in Agent |
| [CVE-2026-109383](https://avd.aquasec.com/nvd/cve-2026-109383) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Certificate validation bypass via dropped TLS options in Agent |
| [CVE-2026-109869](https://avd.aquasec.com/nvd/cve-2026-109869) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unhandled stream error on excessive content encodings |
| [CVE-2026-109869](https://avd.aquasec.com/nvd/cve-2026-109869) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unhandled stream error on excessive content encodings |
| [CVE-2026-19534](https://avd.aquasec.com/nvd/cve-2026-19534) | 🟠 **HIGH** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unrequested WebSocket subprotocol |
| [CVE-2026-19534](https://avd.aquasec.com/nvd/cve-2026-19534) | 🟠 **HIGH** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unrequested WebSocket subprotocol |
| [CVE-2026-87018](https://avd.aquasec.com/nvd/cve-2026-87018) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via TLS renegotiation with mismatched certificate |
| [CVE-2026-87018](https://avd.aquasec.com/nvd/cve-2026-87018) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via TLS renegotiation with mismatched certificate |
| [CVE-2026-109924](https://avd.aquasec.com/nvd/cve-2026-109924) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via memory exhaustion in EventSource client |
| [CVE-2026-109924](https://avd.aquasec.com/nvd/cve-2026-109924) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via memory exhaustion in EventSource client |
| [CVE-2026-109932](https://avd.aquasec.com/nvd/cve-2026-109932) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unbounded WebSocket PONG buffering |
| [CVE-2026-109932](https://avd.aquasec.com/nvd/cve-2026-109932) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unbounded WebSocket PONG buffering |
| [CVE-2026-85024](https://avd.aquasec.com/nvd/cve-2026-85024) | 🟡 **MEDIUM** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unhandled error in WebSocket permessage-deflate decompression |
| [CVE-2026-85024](https://avd.aquasec.com/nvd/cve-2026-85024) | 🟡 **MEDIUM** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unhandled error in WebSocket permessage-deflate decompression |
| [CVE-2026-109383](https://avd.aquasec.com/nvd/cve-2026-109383) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Certificate validation bypass via dropped TLS options in Agent |
| [CVE-2026-109829](https://avd.aquasec.com/nvd/cve-2026-109829) | 🟠 **HIGH** | `undici` | 7.30.1, 8.12.2 | undici: undici: Cache poisoning and information disclosure via improper cross-origin redirect caching |
| [CVE-2026-109869](https://avd.aquasec.com/nvd/cve-2026-109869) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unhandled stream error on excessive content encodings |
| [CVE-2026-19534](https://avd.aquasec.com/nvd/cve-2026-19534) | 🟠 **HIGH** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unrequested WebSocket subprotocol |
| [CVE-2026-84961](https://avd.aquasec.com/nvd/cve-2026-84961) | 🟠 **HIGH** | `undici` | 7.29.1, 8.10.2 | undici: undici: TLS certificate validation bypass in BalancedPool via dropped connect options |
| [CVE-2026-87018](https://avd.aquasec.com/nvd/cve-2026-87018) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via TLS renegotiation with mismatched certificate |
| [CVE-2026-109841](https://avd.aquasec.com/nvd/cve-2026-109841) | 🟡 **MEDIUM** | `undici` | 7.30.1, 8.12.2 | undici: undici: Subresource Integrity bypass via non-lowercase algorithm tokens |
| [CVE-2026-109924](https://avd.aquasec.com/nvd/cve-2026-109924) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via memory exhaustion in EventSource client |
| [CVE-2026-109932](https://avd.aquasec.com/nvd/cve-2026-109932) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unbounded WebSocket PONG buffering |
| [CVE-2026-18149](https://avd.aquasec.com/nvd/cve-2026-18149) | 🟡 **MEDIUM** | `undici` | 7.29.1, 8.10.2 | undici: undici: Denial of Service due to orphaned response body in retry handler |
| [CVE-2026-84890](https://avd.aquasec.com/nvd/cve-2026-84890) | 🟡 **MEDIUM** | `undici` | 7.29.1, 8.10.2 | undici: undici: Denial of Service via unbounded decompression of compressed responses |
| [CVE-2026-84933](https://avd.aquasec.com/nvd/cve-2026-84933) | 🟡 **MEDIUM** | `undici` | 7.29.1, 8.10.2 | undici: undici: Cross-user cookie disclosure via Set-Cookie caching |
| [CVE-2026-85014](https://avd.aquasec.com/nvd/cve-2026-85014) | 🟡 **MEDIUM** | `undici` | 7.29.1, 8.10.2 | undici: undici: Denial of Service via WebSocketStream unclean close |
| [CVE-2026-85024](https://avd.aquasec.com/nvd/cve-2026-85024) | 🟡 **MEDIUM** | `undici` | 6.28.1, 7.29.1, 8.10.2 | undici: undici: Denial of Service via unhandled error in WebSocket permessage-deflate decompression |
| [CVE-2026-87029](https://avd.aquasec.com/nvd/cve-2026-87029) | 🟡 **MEDIUM** | `undici` | 7.30.1, 8.12.2 | undici: undici: Denial of Service via unhandled exception in decompress interceptor |
| [CVE-2026-109383](https://avd.aquasec.com/nvd/cve-2026-109383) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Certificate validation bypass via dropped TLS options in Agent |
| [CVE-2026-109829](https://avd.aquasec.com/nvd/cve-2026-109829) | 🟠 **HIGH** | `undici` | 7.30.1, 8.12.2 | undici: undici: Cache poisoning and information disclosure via improper cross-origin redirect caching |
| [CVE-2026-109869](https://avd.aquasec.com/nvd/cve-2026-109869) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unhandled stream error on excessive content encodings |
| [CVE-2026-87018](https://avd.aquasec.com/nvd/cve-2026-87018) | 🟠 **HIGH** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via TLS renegotiation with mismatched certificate |
| [CVE-2026-109841](https://avd.aquasec.com/nvd/cve-2026-109841) | 🟡 **MEDIUM** | `undici` | 7.30.1, 8.12.2 | undici: undici: Subresource Integrity bypass via non-lowercase algorithm tokens |
| [CVE-2026-109924](https://avd.aquasec.com/nvd/cve-2026-109924) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via memory exhaustion in EventSource client |
| [CVE-2026-109932](https://avd.aquasec.com/nvd/cve-2026-109932) | 🟡 **MEDIUM** | `undici` | 6.29.1, 7.30.1, 8.12.2 | undici: undici: Denial of Service via unbounded WebSocket PONG buffering |
| [CVE-2026-87029](https://avd.aquasec.com/nvd/cve-2026-87029) | 🟡 **MEDIUM** | `undici` | 7.30.1, 8.12.2 | undici: undici: Denial of Service via unhandled exception in decompress interceptor |
| [CVE-2026-140097](https://avd.aquasec.com/nvd/cve-2026-140097) | 🔴 **CRITICAL** | `vite` | 8.3.7, 8.2.5, 8.1.7, 7.3.8, 6.4.6 | vite: vite-plus: Vite: Remote code execution using `__vite-browser-external` virtual module |
| [CVE-2026-140097](https://avd.aquasec.com/nvd/cve-2026-140097) | 🔴 **CRITICAL** | `vite` | 8.3.7, 8.2.5, 8.1.7, 7.3.8, 6.4.6 | vite: vite-plus: Vite: Remote code execution using `__vite-browser-external` virtual module |
| [CVE-2026-112942](https://avd.aquasec.com/nvd/cve-2026-112942) | 🟠 **HIGH** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | launch-editor: launch-editor: Command injection via improper file path validation |
| [CVE-2026-112942](https://avd.aquasec.com/nvd/cve-2026-112942) | 🟠 **HIGH** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | launch-editor: launch-editor: Command injection via improper file path validation |
| [CVE-2026-112943](https://avd.aquasec.com/nvd/cve-2026-112943) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | launch-editor: launch-editor: Arbitrary code execution via improper argument escaping on Windows |
| [CVE-2026-112943](https://avd.aquasec.com/nvd/cve-2026-112943) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | launch-editor: launch-editor: Arbitrary code execution via improper argument escaping on Windows |
| [CVE-2026-112944](https://avd.aquasec.com/nvd/cve-2026-112944) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | launch-editor: launch-editor: Arbitrary command execution via improper filename handling |
| [CVE-2026-112944](https://avd.aquasec.com/nvd/cve-2026-112944) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | launch-editor: launch-editor: Arbitrary command execution via improper filename handling |
| [CVE-2026-112946](https://avd.aquasec.com/nvd/cve-2026-112946) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | vite: Vite: Information disclosure via improper module path handling |
| [CVE-2026-112946](https://avd.aquasec.com/nvd/cve-2026-112946) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4, 8.1.6, 7.3.7, 6.4.4 | vite: Vite: Information disclosure via improper module path handling |
| [CVE-2026-112947](https://avd.aquasec.com/nvd/cve-2026-112947) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4 | vite: vite: Information disclosure via crafted WebAssembly query parameter |
| [CVE-2026-112947](https://avd.aquasec.com/nvd/cve-2026-112947) | 🟡 **MEDIUM** | `vite` | 8.3.3, 8.2.4 | vite: vite: Information disclosure via crafted WebAssembly query parameter |
| [CVE-2026-140009](https://avd.aquasec.com/nvd/cve-2026-140009) | 🟠 **HIGH** | `ws` | 5.2.8, 6.2.7, 7.5.14, 8.23.0 | ws: ws: Denial of Service via unbounded Pong response buffering |
| [CVE-2026-162250](https://avd.aquasec.com/nvd/cve-2026-162250) | 🟠 **HIGH** | `ws` | 5.2.10, 6.2.9, 7.5.16, 8.23.4 | ws is an open source WebSocket client and server for Node.js. From 2.0 ... |
| [CVE-2026-162251](https://avd.aquasec.com/nvd/cve-2026-162251) | 🟠 **HIGH** | `ws` | 5.2.10, 6.2.9, 7.5.16, 8.23.4 | ws is an open source WebSocket client and server for Node.js. From 2.0 ... |
| [CVE-2026-162252](https://avd.aquasec.com/nvd/cve-2026-162252) | 🟠 **HIGH** | `ws` | 5.2.9, 6.2.8, 7.5.15, 8.23.2 | ws is an open source WebSocket client and server for Node.js. From 5.0 ... |
| [CVE-2026-162253](https://avd.aquasec.com/nvd/cve-2026-162253) | 🟠 **HIGH** | `ws` | 5.2.9, 6.2.8, 7.5.15, 8.23.2 | ws is an open source WebSocket client and server for Node.js. Prior to ... |



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/apps/linux/src-tauri/Cargo.lock`
**Type:** cargo


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [CVE-2026-140014](https://avd.aquasec.com/nvd/cve-2026-140014) | 🟡 **MEDIUM** | `cookie` | 0.18.3 | cookie is an HTTP cookie parsing and cookie jar management library for ... |
| [GHSA-wrw7-89jp-8q8g](https://github.com/advisories/GHSA-wrw7-89jp-8q8g) | 🟡 **MEDIUM** | `glib` | 0.20.0 | Unsoundness in `Iterator` and `DoubleEndedIterator` impls for `glib::VariantStrIter` |
| [GHSA-c8m5-c952-6cm4](https://github.com/advisories/GHSA-c8m5-c952-6cm4) | 🟡 **MEDIUM** | `rustls` | 0.23.46, 0.24.0-dev.2 | Rustls: Session Debug formatting exposes TLS master secrets and resumption PSKs |
| [CVE-2026-115905](https://avd.aquasec.com/nvd/cve-2026-115905) | 🔴 **CRITICAL** | `zip` | 9.0.5 | zip2: zip: Critical Parser Differential & Security Control Bypass via Dual-Header Inconsistencies (Zip Cloaking) Leading to Arbitrary File Overwrite & RCE |
| [CVE-2026-115909](https://avd.aquasec.com/nvd/cve-2026-115909) | 🟠 **HIGH** | `zip` | 9.0.0 | zip: zip: Denial of Service via excessive memory allocation in symbolic link extraction |
| [CVE-2026-115906](https://avd.aquasec.com/nvd/cve-2026-115906) | 🟡 **MEDIUM** | `zip` | 9.0.0 | zip: zip: Integrity verification bypass via unverified authentication tag |



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/apps/shared/OpenClawWatchRTC/Cargo.lock`
**Type:** cargo


*No vulnerabilities found.*



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/crates/Cargo.lock`
**Type:** cargo


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [GHSA-c8m5-c952-6cm4](https://github.com/advisories/GHSA-c8m5-c952-6cm4) | 🟡 **MEDIUM** | `rustls` | 0.23.46, 0.24.0-dev.2 | Rustls: Session Debug formatting exposes TLS master secrets and resumption PSKs |



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/node_modules/.pnpm/@microsoft+mxc-sdk@0.8.0/node_modules/@microsoft/mxc-sdk/bin/arm64/_manifest/spdx_2.2/manifest.spdx.json`
**Type:** cargo


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [CVE-2026-115905](https://avd.aquasec.com/nvd/cve-2026-115905) | 🔴 **CRITICAL** | `zip` | 9.0.5 | zip2: zip: Critical Parser Differential & Security Control Bypass via Dual-Header Inconsistencies (Zip Cloaking) Leading to Arbitrary File Overwrite & RCE |
| [CVE-2026-115909](https://avd.aquasec.com/nvd/cve-2026-115909) | 🟠 **HIGH** | `zip` | 9.0.0 | zip: zip: Denial of Service via excessive memory allocation in symbolic link extraction |
| [CVE-2026-115906](https://avd.aquasec.com/nvd/cve-2026-115906) | 🟡 **MEDIUM** | `zip` | 9.0.0 | zip: zip: Integrity verification bypass via unverified authentication tag |



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/node_modules/.pnpm/@microsoft+mxc-sdk@0.8.0/node_modules/@microsoft/mxc-sdk/bin/arm64/_manifest/spdx_2.2/manifest.spdx.json`
**Type:** nuget


*No vulnerabilities found.*



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/node_modules/.pnpm/@microsoft+mxc-sdk@0.8.0/node_modules/@microsoft/mxc-sdk/bin/x64/_manifest/spdx_2.2/manifest.spdx.json`
**Type:** cargo


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [CVE-2026-115905](https://avd.aquasec.com/nvd/cve-2026-115905) | 🔴 **CRITICAL** | `zip` | 9.0.5 | zip2: zip: Critical Parser Differential & Security Control Bypass via Dual-Header Inconsistencies (Zip Cloaking) Leading to Arbitrary File Overwrite & RCE |
| [CVE-2026-115909](https://avd.aquasec.com/nvd/cve-2026-115909) | 🟠 **HIGH** | `zip` | 9.0.0 | zip: zip: Denial of Service via excessive memory allocation in symbolic link extraction |
| [CVE-2026-115906](https://avd.aquasec.com/nvd/cve-2026-115906) | 🟡 **MEDIUM** | `zip` | 9.0.0 | zip: zip: Integrity verification bypass via unverified authentication tag |



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/node_modules/.pnpm/@microsoft+mxc-sdk@0.8.0/node_modules/@microsoft/mxc-sdk/bin/x64/_manifest/spdx_2.2/manifest.spdx.json`
**Type:** nuget


*No vulnerabilities found.*



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/node_modules/.pnpm/@oxlint-tsgolint+linux-x64@7.0.2002/node_modules/@oxlint-tsgolint/linux-x64/tsgolint`
**Type:** gobinary


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [CVE-2026-111943](https://avd.aquasec.com/nvd/cve-2026-111943) | 🟠 **HIGH** | `stdlib` | 1.26.10, 1.27.3 | crypto/x509: golang: crypto/x509: Man-in-the-middle attacks via untrusted intermediate certificates |
| [CVE-2026-78667](https://avd.aquasec.com/nvd/cve-2026-78667) | 🟠 **HIGH** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: golang: Denial of Service via crafted HTTP Range headers |
| [CVE-2026-78669](https://avd.aquasec.com/nvd/cve-2026-78669) | 🟠 **HIGH** | `stdlib` | 1.26.9, 1.27.2 | net/http: net/http/internal/http2: golang.org/x/net/http2: net/http: Denial of Service via excessive HTTP/2 SETTINGS frames |
| [CVE-2026-97031](https://avd.aquasec.com/nvd/cve-2026-97031) | 🟠 **HIGH** | `stdlib` | 1.26.9, 1.27.2 | crypto/tls: golang: crypto/tls: Denial of Service via multiple ECH outer extension references |
| [CVE-2026-97044](https://avd.aquasec.com/nvd/cve-2026-97044) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | net/http: golang: golang: Denial of Service via unrestricted DNS label length in Unicode hostname conversion |
| [CVE-2026-97048](https://avd.aquasec.com/nvd/cve-2026-97048) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | A maliciously-crafted Content-Type or Content-Disposition header could ... |
| [CVE-2026-97049](https://avd.aquasec.com/nvd/cve-2026-97049) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | A Content-Disposition header containing a small field and/or file name ... |
| [CVE-2026-97053](https://avd.aquasec.com/nvd/cve-2026-97053) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | Under certain circumstances, an HTTPS proxy could observe the content  ... |
| [CVE-2026-56866](https://avd.aquasec.com/nvd/cve-2026-56866) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: golang: Cross-user response poisoning via desynchronized HTTP CONNECT connections |
| [CVE-2026-78659](https://avd.aquasec.com/nvd/cve-2026-78659) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang.org/x/net/http2: golang: net/http: Denial of Service via HTTP/2 trailer header memory exhaustion |
| [CVE-2026-78660](https://avd.aquasec.com/nvd/cve-2026-78660) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: golang.org/x/net/http2: net/http: HTTP response smuggling via malformed HTTP/2 framing headers |
| [CVE-2026-78663](https://avd.aquasec.com/nvd/cve-2026-78663) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: net/http/internal/http2: golang: golang.org/x/net/http2: golang: flow control limit bypass via double refund in HTTP/2 server |
| [CVE-2026-94439](https://avd.aquasec.com/nvd/cve-2026-94439) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: net/http: HTTP request smuggling via improper handling of HTTP/1 CONNECT responses |
| [CVE-2026-94440](https://avd.aquasec.com/nvd/cve-2026-94440) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/textproto: mime/multipart: golang: golang: Denial of Service via memory limit bypass in multipart form parsing |
| [CVE-2026-94448](https://avd.aquasec.com/nvd/cve-2026-94448) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | html/template: golang: golang: cross-site scripting via consecutive expressions in JavaScript template literals |
| [CVE-2026-97030](https://avd.aquasec.com/nvd/cve-2026-97030) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | html/template: golang: html/template: Cross-site scripting via improper escaping of yield keyword |
| [CVE-2026-97032](https://avd.aquasec.com/nvd/cve-2026-97032) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: net/http/internal/http2: golang: golang.org/x/net/http2: net/http: Denial of Service via concurrent HPACK encoder modification |
| [CVE-2026-97047](https://avd.aquasec.com/nvd/cve-2026-97047) | 🟡 **MEDIUM** | `stdlib` | 1.26.12, 1.27.5 | A malicious backend returning a very large number of trailers could ca ... |
| [CVE-2026-97054](https://avd.aquasec.com/nvd/cve-2026-97054) | 🟡 **MEDIUM** | `stdlib` | 1.26.11, 1.27.4 | net/http: golang: net/http: Denial of Service via race condition when handling oversized HTTP/1 requests |



*No misconfigurations found.*



*No secrets found.*


---

## Target: `app/node_modules/.pnpm/@typescript+typescript-linux-x64@7.1.0-dev.20260920.1/node_modules/@typescript/typescript-linux-x64/lib/tsc`
**Type:** gobinary


### Vulnerabilities
| ID | Severity | Package | Fixed Version | Title |
| --- | --- | --- | --- | --- |
| [CVE-2026-111943](https://avd.aquasec.com/nvd/cve-2026-111943) | 🟠 **HIGH** | `stdlib` | 1.26.10, 1.27.3 | crypto/x509: golang: crypto/x509: Man-in-the-middle attacks via untrusted intermediate certificates |
| [CVE-2026-78667](https://avd.aquasec.com/nvd/cve-2026-78667) | 🟠 **HIGH** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: golang: Denial of Service via crafted HTTP Range headers |
| [CVE-2026-78669](https://avd.aquasec.com/nvd/cve-2026-78669) | 🟠 **HIGH** | `stdlib` | 1.26.9, 1.27.2 | net/http: net/http/internal/http2: golang.org/x/net/http2: net/http: Denial of Service via excessive HTTP/2 SETTINGS frames |
| [CVE-2026-97031](https://avd.aquasec.com/nvd/cve-2026-97031) | 🟠 **HIGH** | `stdlib` | 1.26.9, 1.27.2 | crypto/tls: golang: crypto/tls: Denial of Service via multiple ECH outer extension references |
| [CVE-2026-97044](https://avd.aquasec.com/nvd/cve-2026-97044) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | net/http: golang: golang: Denial of Service via unrestricted DNS label length in Unicode hostname conversion |
| [CVE-2026-97048](https://avd.aquasec.com/nvd/cve-2026-97048) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | A maliciously-crafted Content-Type or Content-Disposition header could ... |
| [CVE-2026-97049](https://avd.aquasec.com/nvd/cve-2026-97049) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | A Content-Disposition header containing a small field and/or file name ... |
| [CVE-2026-97050](https://avd.aquasec.com/nvd/cve-2026-97050) | 🟠 **HIGH** | `stdlib` | 1.27.5 | When using the ReportErrorsWithLegacySemantics(true) option (always se ... |
| [CVE-2026-97053](https://avd.aquasec.com/nvd/cve-2026-97053) | 🟠 **HIGH** | `stdlib` | 1.26.12, 1.27.5 | Under certain circumstances, an HTTPS proxy could observe the content  ... |
| [CVE-2026-56866](https://avd.aquasec.com/nvd/cve-2026-56866) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: golang: Cross-user response poisoning via desynchronized HTTP CONNECT connections |
| [CVE-2026-78659](https://avd.aquasec.com/nvd/cve-2026-78659) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang.org/x/net/http2: golang: net/http: Denial of Service via HTTP/2 trailer header memory exhaustion |
| [CVE-2026-78660](https://avd.aquasec.com/nvd/cve-2026-78660) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: golang.org/x/net/http2: net/http: HTTP response smuggling via malformed HTTP/2 framing headers |
| [CVE-2026-78663](https://avd.aquasec.com/nvd/cve-2026-78663) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: net/http/internal/http2: golang: golang.org/x/net/http2: golang: flow control limit bypass via double refund in HTTP/2 server |
| [CVE-2026-94439](https://avd.aquasec.com/nvd/cve-2026-94439) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: golang: net/http: HTTP request smuggling via improper handling of HTTP/1 CONNECT responses |
| [CVE-2026-94440](https://avd.aquasec.com/nvd/cve-2026-94440) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/textproto: mime/multipart: golang: golang: Denial of Service via memory limit bypass in multipart form parsing |
| [CVE-2026-94448](https://avd.aquasec.com/nvd/cve-2026-94448) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | html/template: golang: golang: cross-site scripting via consecutive expressions in JavaScript template literals |
| [CVE-2026-97030](https://avd.aquasec.com/nvd/cve-2026-97030) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | html/template: golang: html/template: Cross-site scripting via improper escaping of yield keyword |
| [CVE-2026-97032](https://avd.aquasec.com/nvd/cve-2026-97032) | 🟡 **MEDIUM** | `stdlib` | 1.26.9, 1.27.2 | net/http: net/http/internal/http2: golang: golang.org/x/net/http2: net/http: Denial of Service via concurrent HPACK encoder modification |
| [CVE-2026-97047](https://avd.aquasec.com/nvd/cve-2026-97047) | 🟡 **MEDIUM** | `stdlib` | 1.26.12, 1.27.5 | A malicious backend returning a very large number of trailers could ca ... |
| [CVE-2026-97054](https://avd.aquasec.com/nvd/cve-2026-97054) | 🟡 **MEDIUM** | `stdlib` | 1.26.11, 1.27.4 | net/http: golang: net/http: Denial of Service via race condition when handling oversized HTTP/1 requests |



*No misconfigurations found.*



*No secrets found.*


---
