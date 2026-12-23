# SSRF & DNS Rebinding – Cybersecurity Notes

> Practical study notes on Server-Side Request Forgery (SSRF), DNS Rebinding, browser security boundaries, and defensive controls.

[![Topic](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue)]()
[![Level](https://img.shields.io/badge/Level-Beginner%20%7C%20Intermediate-green)]()
[![Notes](https://img.shields.io/badge/Type-Study%20Notes-orange)]()

## Overview

This repository collects cybersecurity study notes about **Server-Side Request Forgery (SSRF)** and related security concepts. It explains how a server can be abused to make requests to destinations selected or influenced by a user, why internal services may be exposed, and how developers and defenders can reduce the risk.

The notes also cover DNS Rebinding, Same-Origin Policy (SOP), egress filtering, secure request design, and useful HTTP response status codes.

## Table of Contents

- [1. SSRF Fundamentals](#1-ssrf-fundamentals)
- [2. How an SSRF Scenario Works](#2-how-an-ssrf-scenario-works)
- [3. Important SSRF Concepts](#3-important-ssrf-concepts)
- [4. DNS Rebinding](#4-dns-rebinding)
- [5. Same-Origin Policy (SOP)](#5-same-origin-policy-sop)
- [6. Egress Filtering](#6-egress-filtering)
- [7. Preventing SSRF](#7-preventing-ssrf)
- [8. Secure HTTP Request Handling](#8-secure-http-request-handling)
- [9. HTTP Status Codes](#9-http-status-codes)
- [10. Defensive Monitoring Perspective](#10-defensive-monitoring-perspective)
- [11. Key Takeaways](#11-key-takeaways)

---

## 1. SSRF Fundamentals

**SSRF (Server-Side Request Forgery)** is a web application vulnerability in which an attacker can influence a server-side request to an unintended destination.

A typical situation occurs when an application accepts a URL or destination from a user and the server fetches it without sufficient validation.

### Why is SSRF dangerous?

A user may not be authorized to access an internal service directly. However, the web server may be able to reach that service because it is connected to the internal network or has access to resources unavailable from the public internet.

In this situation:

- The attacker controls or influences the destination.
- The vulnerable application makes the request.
- The server may reach internal services that the attacker cannot access directly.

**Important:** The key issue is not simply that a URL can be changed. The issue is that the server makes a request to a destination that has not been safely validated and authorized.

## 2. How an SSRF Scenario Works

A simplified flow:

```text
Attacker / User
      |
      | Supplies a destination controlled by the user
      v
Vulnerable Web Application
      |
      | Fetches the destination without proper validation
      v
Internal Service / Resource
      |
      | The server may be able to reach it
      v
Response is handled by the application
```

### Key observations

1. The user controls or influences the destination.
2. The web application receives the request.
3. The application performs the outbound request.
4. The destination may be an internal service or another restricted resource.
5. The attacker may learn information from the response, depending on how the application handles it.

The attacker does **not** necessarily access the internal resource directly. The vulnerable server makes the request on the attacker's behalf.

### Trust boundary

The application must not assume that a destination is safe just because the request originates from its own server.

## 3. Important SSRF Concepts

### User-controlled destination

A URL, hostname, or other destination value supplied or influenced by a user.

### Internal service

A service reachable from the server's network but not necessarily reachable from the public internet.

### Vulnerable endpoint

An application endpoint that accepts input and uses it to perform an operation without sufficient validation or authorization.

### Vulnerable endpoint vs. vulnerable device

A **vulnerable endpoint** in a web application context is an application route or function that can be abused. A **vulnerable device/host** is a network-connected system with weaknesses such as unpatched software, weak configuration, or missing security controls. These terms are related but are not interchangeable.

## 4. DNS Rebinding

**DNS Rebinding** is a technique in which an attacker manipulates DNS responses over time so that a domain name can resolve to different IP addresses.

A common security concern is that a victim's browser may initially resolve an attacker-controlled domain to an expected address, then later receive a DNS response that points to a different address, potentially including a private network destination.

### Why it matters

DNS Rebinding can be used to challenge assumptions made by browser-based applications and network services about the relationship between a hostname and its IP address.

### Defensive considerations

- Resolve hostnames and validate the resulting IP addresses.
- Check every resolved address, including all addresses returned for a hostname.
- Re-check the destination at connection time to reduce DNS time-of-check/time-of-use issues.
- Reject loopback, private, link-local, and other prohibited address ranges when they are not required.
- Do not rely only on a hostname allowlist without validating where it resolves.
- Apply network segmentation and authentication to internal services.

**Important distinction:** DNS Rebinding and SSRF are different issues. DNS Rebinding manipulates DNS resolution; SSRF abuses a server-side request capability. They can overlap, but one is not simply another name for the other.

## 5. Same-Origin Policy (SOP)

The **Same-Origin Policy (SOP)** is a browser security mechanism that restricts how a document or script from one origin can interact with resources from another origin.

An origin is defined by three components:

1. **Scheme / Protocol** – for example, `https`
2. **Host / Domain** – for example, `example.com`
3. **Port** – for example, `443`

A change in any of these components generally means the resource has a different origin.

### SOP and SSRF

SOP is a browser-side security boundary. It does not validate server-side outbound requests and does not, by itself, prevent SSRF.

## 6. Egress Filtering

**Egress filtering** means inspecting and controlling outbound network traffic leaving a network.

It is commonly implemented through firewalls, network security controls, or intrusion prevention systems (IPS).

### Why it helps

Egress filtering can add a layer of defense by restricting which destinations and ports servers are allowed to contact.

For example, a web application server may only need to communicate with a small set of approved external services. Network rules can restrict unnecessary outbound access and block access to sensitive internal network ranges.

### Two useful security decisions

- **Request/fetch decision:** Is this application allowed to make this outbound request?
- **Target-service decision:** Is the destination service authorized to provide this resource to this requester?

Egress filtering is defense-in-depth. It does not replace secure application-level destination validation.

## 7. Preventing SSRF

### 7.1 Prefer allowlisted identifiers over arbitrary URLs

Instead of allowing a user to submit any URL, accept a known identifier or approved service name. The application should map that identifier to a predefined destination.

This reduces the amount of destination information controlled by the user.

### 7.2 Validate destinations

- Allow only required schemes and protocols.
- Use an explicit allowlist where practical.
- Resolve hostnames and validate the resulting IP addresses.
- Block loopback, private, link-local, and other restricted ranges unless explicitly required.
- Handle IPv4 and IPv6 consistently.
- Revalidate after DNS resolution and before connecting.
- Avoid relying on string matching alone.

### 7.3 Control redirects

Disable automatic redirect following where possible. If redirects are required, validate every redirect destination before following it. A safe initial URL can redirect to an unsafe destination.

### 7.4 Apply network segmentation

Separate public-facing application systems from sensitive internal services. Limit which internal systems the application server can reach.

### 7.5 Require authentication and authorization

Internal services should validate the identity and permissions of callers. Being reachable from an internal network should not automatically grant access.

### 7.6 Use timeouts and response limits

Set connection/read timeouts and limit the amount of data the application accepts from a remote response. This reduces resource-exhaustion risks and limits unnecessary data handling.

### 7.7 Validate request metadata

Validate expected headers and request properties. Do not trust user-controlled host or forwarding headers as proof that a destination is safe.

## 8. Secure HTTP Request Handling

When an application must fetch remote resources, use a controlled request flow:

1. Validate the requested destination against an approved policy.
2. Validate DNS results and the final network destination.
3. Verify TLS certificates when using HTTPS.
4. Disable redirects, or validate every redirect target.
5. Allow only the required HTTP methods.
6. Apply connection and read timeouts.
7. Set a maximum response size and stop reading when the limit is reached.
8. Accept only expected response types and status codes.
9. Log the destination, decision, and result without exposing secrets.

### Notes on response-size limits

A response-size limit should be selected according to the application's actual requirements. A small fixed limit may be appropriate for a specific API, but it is not a universal value.

### HTTPS is not an SSRF prevention control

HTTPS protects data in transit and helps authenticate the remote server through certificate validation. It does **not** prove that the destination is authorized or safe. An HTTPS request can still be sent to an unintended internal or external destination.

## 9. HTTP Status Codes

These are useful status codes to recognize when reviewing HTTP behavior:

| Status | Meaning | General interpretation |
|---|---|---|
| `200 OK` | Successful response | The request was processed successfully. |
| `302 Found` | Redirect | The client is directed to another URL. |
| `400 Bad Request` | Client request error | The server cannot or will not process the request due to a client-side issue. |
| `405 Method Not Allowed` | Unsupported method | The method is not allowed for the requested resource. |
| `502 Bad Gateway` | Gateway error | A server acting as a gateway or proxy received an invalid response from an upstream server. |

A `200 OK` response does not automatically mean that the fetched content is trusted or safe. Applications must still validate the response.

## 10. Defensive Monitoring Perspective

From a SOC or defensive security perspective, SSRF-related investigation can include:

- Reviewing application logs for unusual user-supplied destinations.
- Identifying outbound requests from application servers to unexpected destinations.
- Monitoring attempts to reach loopback, private, link-local, or sensitive internal address ranges.
- Investigating unusual DNS resolution changes.
- Reviewing firewall and egress-filtering logs.
- Correlating application activity with DNS, proxy, firewall, and endpoint telemetry.
- Checking whether a request was blocked, allowed, redirected, or timed out.

### Baseline and comparison

Recording normal application request behavior can help defenders identify deviations later. Useful fields may include:

- Timestamp
- Source application/server
- Requested hostname
- Resolved destination IP
- Destination port
- HTTP method and status
- Redirect behavior
- Allow/block decision

Avoid logging credentials, authorization tokens, or sensitive response bodies.

## 11. Key Takeaways

- SSRF happens when an application can be made to send requests to unintended destinations.
- The server may have access to internal resources that the external user cannot reach directly.
- DNS Rebinding manipulates DNS resolution and can undermine assumptions about hostnames.
- SOP is a browser security mechanism; it is not a server-side SSRF defense.
- Egress filtering limits outbound connectivity and provides defense-in-depth.
- Use destination allowlists, DNS/IP validation, redirect controls, network segmentation, authentication, timeouts, and response-size limits.
- HTTPS protects transport security, but does not make an unsafe destination safe.

---

## Disclaimer

This repository is for educational and defensive cybersecurity learning. Use these concepts only in systems you own or are explicitly authorized to assess.

## References

- [OWASP – Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP – Server-Side Request Forgery (SSRF)](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)
- [MDN – Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- [OWASP Top 10 – Broken Access Control](https://owasp.org/Top10/A01_2025-Broken_Access_Control/)

---

**Author:** Omar Abdalla  
**Focus:** Cybersecurity | Web Application Security | Defensive Security
