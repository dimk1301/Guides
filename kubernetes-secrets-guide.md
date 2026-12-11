# Kubernetes Secrets Explained: Store Passwords, Protect Sensitive Data and Enable Encryption at Rest

*A hands-on guide to creating Secrets, delivering them to Pods, and protecting them in `etcd`.*

**Audience:** developers and DevOps engineers new to Kubernetes Secrets
**Reading time:** ~20 minutes (plus ~30 minutes if you follow the hands-on steps)
**Works with:** any Kubernetes cluster for Sections 1–7; Sections 8–12 need control-plane access (self-managed or kubeadm clusters)

---

## TL;DR

- A **Secret** keeps passwords, tokens and keys out of your code and images.
- Secret values are **Base64-encoded, not encrypted**. Anyone who can read the Secret can decode it in one command.
- Real protection comes from **layers**: RBAC (who can read it), encryption at rest (what is stored in `etcd`), and good habits (Git, logs, environment variables).
- Turning on encryption at rest **does not encrypt existing Secrets**. You must rewrite them.
- On managed Kubernetes (EKS, GKE, AKS) encryption at rest is enabled through the cloud provider, not by editing API server files. See [Section 9](#9-enabling-encryption-at-rest).
- Do not mix up **TLS certificates** (secure connections to etcd), the **encryption key** (secures stored data) and **application certificates**. See [Section 8](#8-certificates-and-keys-who-needs-what).

## Contents

1. [What are Kubernetes Secrets?](#1-what-are-kubernetes-secrets)
2. [Creating a Secret](#2-creating-a-secret)
3. [Viewing and decoding a Secret](#3-viewing-and-decoding-a-secret)
4. [Using a Secret in a Pod](#4-using-a-secret-in-a-pod)
5. [Base64 is not encryption](#5-base64-is-not-encryption)
6. [Controlling access with RBAC](#6-controlling-access-with-rbac)
7. [Encryption at rest: how Secrets are stored in etcd](#7-encryption-at-rest-how-secrets-are-stored-in-etcd)
8. [Certificates and keys: who needs what](#8-certificates-and-keys-who-needs-what)
9. [Enabling encryption at rest](#9-enabling-encryption-at-rest)
10. [Going further: KMS v2 and external key management](#10-going-further-kms-v2-and-external-key-management)
11. [Encrypting Secrets that already exist](#11-encrypting-secrets-that-already-exist)
12. [Rotating encryption keys](#12-rotating-encryption-keys)
13. [Best practices](#13-best-practices)
14. [Common mistakes](#14-common-mistakes)
15. [Troubleshooting](#15-troubleshooting)
16. [Cleanup](#16-cleanup)
17. [Command cheat sheet](#17-command-cheat-sheet)
18. [Further reading](#18-further-reading)

### Key terms

| Term | Meaning |
| :--- | :--- |
| **etcd** | The key-value database where Kubernetes stores all cluster state, including Secrets |
| **kube-apiserver** | The control-plane component that receives every request and reads/writes `etcd` |
| **RBAC** | Role-Based Access Control: rules for who may do what in the cluster |
| **Encryption at rest** | Encrypting data before it is written to disk, here, before it is written to `etcd` |
| **KMS** | Key Management Service: an external system that holds your master encryption key |
| **DEK / KEK** | Data Encryption Key (encrypts your data) / Key Encryption Key (encrypts the DEK) |
| **CA** | Certificate Authority: the trusted issuer whose signature makes a certificate valid |
| **TLS / mTLS** | Encrypted connections; in *mutual* TLS both sides present a certificate |
| **PEM** | Text format for certificates and keys (`-----BEGIN ...-----`) |

---

## Introduction: where should passwords live?

Imagine a Python web application running on Kubernetes. It connects to a MySQL database, and everything works. Then you look at the configuration: the database host, username and password are written directly in the source code.

That raises uncomfortable questions:

- What happens when the password has to change?
- What if another developer, or an attacker, gets access to the repository?
- What if each environment (dev, staging, production) needs different credentials?

Hardcoded credentials are hard to rotate and easy to leak. Kubernetes solves this with **Secrets**: objects that store sensitive values separately from your code and container image.

> **Important:** Creating a Secret does **not** make your data fully secure. By default, Secret values are only Base64-encoded, and they are stored unencrypted in `etcd`. This guide takes you from creating a Secret to protecting it at every layer.

---

## 1. What are Kubernetes Secrets?

A Secret is a Kubernetes object that holds a small amount of sensitive data, such as a password, API token or TLS key. Your application receives the values at runtime instead of containing them.

For our example, a MySQL-backed app needs three values:

- Database host
- Database user
- Database password

### ConfigMap vs Secret

Both objects deliver configuration to Pods. They differ in intent and handling.

| | ConfigMap | Secret |
| :--- | :--- | :--- |
| **Purpose** | Non-sensitive settings | Sensitive values |
| **Typical content** | App mode, feature flags, URLs | Passwords, API keys, tokens, TLS keys |
| **Stored in API as** | Plain text | Base64-encoded |
| **Encrypted in etcd by default?** | No | No |
| **Size limit** | 1 MiB | 1 MiB |

Use this rule of thumb:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 470" width="100%" style="max-width:960px;height:auto;display:block;margin:1em auto" role="img" aria-labelledby="f1-t f1-d" xmlns:c2pa="http://c2pa.org/manifest"><title id="f1-t">ConfigMap or Secret?</title><desc id="f1-d">Decision guide: if leaking a value would cause harm, use a Secret; otherwise use a ConfigMap.</desc><defs><linearGradient id="f1-hdr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#1e3a8a"/><stop offset="1" stop-color="#2563eb"/></linearGradient><filter id="f1-sh" x="-5%" y="-5%" width="110%" height="120%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.12"/></filter><marker id="f1-a-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#64748b"/></marker><marker id="f1-a-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#2563eb"/></marker><marker id="f1-a-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#7c3aed"/></marker><marker id="f1-a-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#16a34a"/></marker><marker id="f1-a-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#d97706"/></marker><marker id="f1-a-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#dc2626"/></marker></defs><rect width="960" height="470" rx="16" fill="#f8fafc"/><path d="M0 64 V16 A16 16 0 0 1 16 0 H944 A16 16 0 0 1 960 16 V64 Z" fill="url(#f1-hdr)"/><text x="32" y="30" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="22" font-weight="700" fill="#ffffff" text-anchor="start">ConfigMap or Secret?</text><text x="32" y="50" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#bfdbfe" text-anchor="start">A one-question decision guide</text><path d="M400 160 L400 196 L245 196 L245 228" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f1-a-blue)"/><path d="M560 160 L560 196 L715 196 L715 228" fill="none" stroke="#7c3aed" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f1-a-purple)"/><rect x="300" y="90" width="360" height="70" rx="14" fill="#ffffff" stroke="#94a3b8" stroke-width="1.5" filter="url(#f1-sh)"/><text x="480" y="121" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#0f172a" text-anchor="middle">Would it cause harm</text><text x="480" y="143" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#0f172a" text-anchor="middle">if this value leaked?</text><rect x="420.0" y="79.0" width="120" height="22" rx="11.0" fill="#e2e8f0" stroke="#94a3b8"/><text x="480" y="93.8" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="600" fill="#334155" text-anchor="middle">ASK YOURSELF</text><rect x="298.0" y="183.0" width="48" height="26" rx="13.0" fill="#dbeafe" stroke="#93c5fd"/><text x="322" y="200.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#1e40af" text-anchor="middle">No</text><rect x="611.0" y="183.0" width="52" height="26" rx="13.0" fill="#ede9fe" stroke="#c4b5fd"/><text x="637" y="200.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#5b21b6" text-anchor="middle">Yes</text><rect x="60" y="230" width="370" height="180" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f1-sh)"/><circle cx="100" cy="268" r="22" fill="#2563eb"/><rect x="90.88" y="256.0" width="18.240000000000002" height="24" rx="2" fill="none" stroke="#ffffff" stroke-width="2.2"/><path d="M95.2 263.2 h9.600000000000001 M95.2 268 h9.600000000000001 M95.2 272.8 h6.0" stroke="#ffffff" stroke-width="2" stroke-linecap="round"/><text x="135" y="265" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="20" font-weight="700" fill="#1e3a8a" text-anchor="start">ConfigMap</text><text x="135" y="286" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">Non-sensitive configuration</text><path d="M80 304 L410 304" fill="none" stroke="#64748b" stroke-width="1" stroke-linejoin="round" stroke-linecap="round"/><circle cx="92" cy="322" r="4" fill="#2563eb"/><text x="106" y="326" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="400" fill="#1e293b" text-anchor="start">APP_MODE=production</text><circle cx="92" cy="342" r="4" fill="#2563eb"/><text x="106" y="346" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="400" fill="#1e293b" text-anchor="start">Feature flags</text><circle cx="92" cy="362" r="4" fill="#2563eb"/><text x="106" y="366" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="400" fill="#1e293b" text-anchor="start">Service URLs and hostnames</text><rect x="150.0" y="382.0" width="190" height="24" rx="12.0" fill="#dbeafe" stroke="#93c5fd"/><text x="245" y="398.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#1e40af" text-anchor="middle">Stored as plain text</text><rect x="530" y="230" width="370" height="180" rx="14" fill="#faf5ff" stroke="#c4b5fd" stroke-width="1.5" filter="url(#f1-sh)"/><circle cx="570" cy="268" r="22" fill="#7c3aed"/><path d="M563.84 263.6 v-3.3 a6.16 6.16 0 0 1 12.32 0 v3.3" fill="none" stroke="#ffffff" stroke-width="2.6399999999999997" stroke-linecap="round"/><rect x="559.0" y="263.6" width="22" height="15.399999999999999" rx="2.6399999999999997" fill="#ffffff"/><text x="605" y="265" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="20" font-weight="700" fill="#4c1d95" text-anchor="start">Secret</text><text x="605" y="286" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">Sensitive values</text><path d="M550 304 L880 304" fill="none" stroke="#64748b" stroke-width="1" stroke-linejoin="round" stroke-linecap="round"/><circle cx="562" cy="322" r="4" fill="#7c3aed"/><text x="576" y="326" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="400" fill="#1e293b" text-anchor="start">DB_PASSWORD</text><circle cx="562" cy="342" r="4" fill="#7c3aed"/><text x="576" y="346" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="400" fill="#1e293b" text-anchor="start">API keys and tokens</text><circle cx="562" cy="362" r="4" fill="#7c3aed"/><text x="576" y="366" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="400" fill="#1e293b" text-anchor="start">TLS private keys</text><rect x="580.0" y="382.0" width="270" height="24" rx="12.0" fill="#ede9fe" stroke="#c4b5fd"/><text x="715" y="398.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#5b21b6" text-anchor="middle">Base64-encoded: protect with RBAC + encryption</text><text x="480" y="447" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="600" fill="#475569" text-anchor="middle">Rule of thumb: when in doubt, treat it as a Secret.</text><rect x="0.75" y="0.75" width="958.5" height="468.5" rx="16" fill="none" stroke="#cbd5e1" stroke-width="1.5"/><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTowMzdiYTgxZi0wNmRkLTQyYjUtYjBmYS0zMTliMjY5MzllNTgAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaCp7WVOE+tmQErkwgJ13teMAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDpiYmVmYjY5NC02YmYxLTQ5OGMtOTg5Zi01NTEzMTE3MDgwMmVscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoRBOu9X/XaOuDFVvp3BttFQAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggJdIL31sFiIIeXgZfR/+2MV1WKFgrDrPwgtjBAPf5faukZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaLe8zUiDeAdzWplL5VkOGo8AAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYILs8mkysQoatqBnDGGulOJmHhNnp4MfRDOVePtkCqXYuZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GSEgZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjAzN2JhODFmLTA2ZGQtNDJiNS1iMGZhLTMxOWIyNjkzOWU1OC9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjAzZTZjYjI1LTNmYmQtNGI0ZC04ODAyLTliNzk4M2Y0MTVjOHJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCAl0gvfWwWIgh5eBl9H/7YxXVYoWCsOs/CC2MEA9/l9q6JjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggDuJiryq3LghijHuMPhU+GZHBXCyfj702nKNTd1mlACSiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFgggvxM1UJ3kLJl8w+IF6nWx49EHXN7/pCncRYlH1ENul50Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQAG5ADdyGdAg0Pj9LdUkq/O1DEv3ODnFz1P7MD3fygrJNBBgknn4++L/BwKDVzqFohoCspOZ802ODTlCSc4ODG8=</c2pa:manifest></metadata></svg>

> **Note:** A Secret is only *labelled* sensitive. Kubernetes treats it more carefully (for example, `kubectl describe` hides its values), but real protection requires RBAC and encryption at rest, covered later.

### Where Secrets and ConfigMaps fit in an application

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 580" width="100%" style="max-width:960px;height:auto;display:block;margin:1em auto" role="img" aria-labelledby="f2-t f2-d" xmlns:c2pa="http://c2pa.org/manifest"><title id="f2-t">Application architecture</title><desc id="f2-d">A user reaches a load balancer and a Django deployment of three pods inside a Kubernetes cluster. The Django pods query a MySQL pod. A ConfigMap feeds the Django pods; a Secret feeds both Django and MySQL.</desc><defs><linearGradient id="f2-hdr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#1e3a8a"/><stop offset="1" stop-color="#2563eb"/></linearGradient><filter id="f2-sh" x="-5%" y="-5%" width="110%" height="120%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.12"/></filter><marker id="f2-a-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#64748b"/></marker><marker id="f2-a-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#2563eb"/></marker><marker id="f2-a-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#7c3aed"/></marker><marker id="f2-a-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#16a34a"/></marker><marker id="f2-a-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#d97706"/></marker><marker id="f2-a-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#dc2626"/></marker></defs><rect width="960" height="580" rx="16" fill="#f8fafc"/><path d="M0 64 V16 A16 16 0 0 1 16 0 H944 A16 16 0 0 1 960 16 V64 Z" fill="url(#f2-hdr)"/><text x="32" y="30" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="22" font-weight="700" fill="#ffffff" text-anchor="start">Application architecture</text><text x="32" y="50" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#bfdbfe" text-anchor="start">Where ConfigMaps and Secrets fit</text><rect x="200" y="90" width="730" height="470" rx="16" fill="#ffffff" stroke="#2563eb" stroke-width="2" stroke-dasharray="8 6"/><rect x="225.0" y="77.0" width="150" height="26" rx="13.0" fill="#1e3a8a" stroke="#1e3a8a"/><text x="300" y="94.5" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle">Kubernetes cluster</text><circle cx="100" cy="120" r="30" fill="#e2e8f0" stroke="#94a3b8" stroke-width="2"/><circle cx="100" cy="112" r="9" fill="#64748b"/><path d="M82 136 a18 14 0 0 1 36 0 z" fill="#64748b"/><text x="100" y="170" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="600" fill="#334155" text-anchor="middle">User</text><path d="M100 178 L100 205" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f2-a-slate)"/><rect x="30" y="205" width="140" height="60" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f2-sh)"/><text x="100" y="240" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="700" fill="#1e3a8a" text-anchor="middle">Load balancer</text><path d="M170 235 L235 235" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f2-a-slate)"/><rect x="235" y="130" width="390" height="190" rx="14" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.5" filter="url(#f2-sh)"/><rect x="340.0" y="117.0" width="180" height="26" rx="13.0" fill="#d97706" stroke="#d97706"/><text x="430" y="134.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle">Django Deployment</text><rect x="255" y="168" width="100" height="90" rx="10" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5"/><text x="305" y="206" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#1e3a8a" text-anchor="middle">Pod</text><text x="305" y="228" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#475569" text-anchor="middle">django-app</text><rect x="380" y="168" width="100" height="90" rx="10" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5"/><text x="430" y="206" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#1e3a8a" text-anchor="middle">Pod</text><text x="430" y="228" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#475569" text-anchor="middle">django-app</text><rect x="505" y="168" width="100" height="90" rx="10" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5"/><text x="555" y="206" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#1e3a8a" text-anchor="middle">Pod</text><text x="555" y="228" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#475569" text-anchor="middle">django-app</text><text x="430" y="294" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#92400e" text-anchor="middle">3 replicas</text><rect x="235" y="420" width="390" height="120" rx="14" fill="#f0fdf4" stroke="#86efac" stroke-width="1.5" filter="url(#f2-sh)"/><rect x="345.0" y="407.0" width="170" height="26" rx="13.0" fill="#16a34a" stroke="#16a34a"/><text x="430" y="424.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle">MySQL Deployment</text><rect x="345" y="452" width="170" height="72" rx="10" fill="#ffffff" stroke="#bbf7d0" stroke-width="1.5"/><text x="430" y="482" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#166534" text-anchor="middle">Pod: mysql</text><text x="430" y="504" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#475569" text-anchor="middle">port 3306</text><path d="M430 320 L430 405" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f2-a-slate)"/><rect x="378.0" y="350.0" width="104" height="24" rx="12.0" fill="#ffffff" stroke="#cbd5e1"/><text x="430" y="366.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#334155" text-anchor="middle">SQL queries</text><rect x="690" y="130" width="210" height="110" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f2-sh)"/><circle cx="722" cy="162" r="17" fill="#2563eb"/><rect x="715.92" y="154.0" width="12.16" height="16" rx="2" fill="none" stroke="#ffffff" stroke-width="2.2"/><path d="M718.8 158.8 h6.4 M718.8 162 h6.4 M718.8 165.2 h4.0" stroke="#ffffff" stroke-width="2" stroke-linecap="round"/><text x="748" y="168" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#1e3a8a" text-anchor="start">ConfigMap</text><text x="710" y="200" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">APP_MODE, feature flags</text><text x="710" y="221" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">service URLs</text><rect x="690" y="290" width="210" height="150" rx="14" fill="#faf5ff" stroke="#c4b5fd" stroke-width="1.5" filter="url(#f2-sh)"/><circle cx="722" cy="322" r="17" fill="#7c3aed"/><path d="M717.52 318.79999999999995 v-2.4 a4.48 4.48 0 0 1 8.96 0 v2.4" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round"/><rect x="714.0" y="318.79999999999995" width="16" height="11.2" rx="1.92" fill="#ffffff"/><text x="748" y="328" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#4c1d95" text-anchor="start">Secret</text><text x="710" y="368" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">DB_USER</text><text x="710" y="390" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">DB_PASSWORD</text><text x="710" y="412" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">API_KEY</text><path d="M690 185 L625 185" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" stroke-dasharray="7 5" marker-end="url(#f2-a-blue)"/><path d="M690 310 L660 310 L660 250 L625 250" fill="none" stroke="#7c3aed" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" stroke-dasharray="7 5" marker-end="url(#f2-a-purple)"/><path d="M690 385 L660 385 L660 485 L625 485" fill="none" stroke="#7c3aed" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" stroke-dasharray="7 5" marker-end="url(#f2-a-purple)"/><rect x="30" y="330" width="150" height="120" rx="12" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5"/><text x="46" y="354" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="700" fill="#334155" text-anchor="start">Legend</text><path d="M46 380 L78 380" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><text x="88" y="384" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#334155" text-anchor="start">Traffic</text><path d="M46 404 L78 404" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" stroke-dasharray="7 5"/><text x="88" y="408" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#334155" text-anchor="start">Config values</text><path d="M46 428 L78 428" fill="none" stroke="#7c3aed" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" stroke-dasharray="7 5"/><text x="88" y="432" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#334155" text-anchor="start">Secret values</text><rect x="0.75" y="0.75" width="958.5" height="578.5" rx="16" fill="none" stroke="#cbd5e1" stroke-width="1.5"/><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo0NzJjNGFmMi04MzVkLTQ2ZWQtODgwNi1hNzdlYTMxOTE4MDIAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaKUtByv2LAe4Bq5xyNA28e0AAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDowM2E4YzBiMS02NDBjLTQ4MGEtODMzZi01ZGVkZTUxOTkyOTlscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNom/datlD9KkCn2IeOOBt/awAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggQQ1bhO/R36g02RRk2ajmoIm0Z5LVMWLcS3V4CXY4rFikZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaNiptcE+d7ln+Oeks05u4GUAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIGoCYrsnRB6wOb8e+0Rwmm5ZsmqWOB33UUmH+JDH0PwiZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GSyLZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjQ3MmM0YWYyLTgzNWQtNDZlZC04ODA2LWE3N2VhMzE5MTgwMi9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjE1NDZmYmYzLWJiN2ItNGZkNC05ZmFmLTYwYTQ3NzkxZWIyOXJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCBBDVuE79HfqDTZFGTZqOagibRnktUxYtxLdXgJdjisWKJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggyn7HieEVHEFOxQ2k6ejnZbKwMRH4h8VXaUZIL4fE3OGiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFgg2yyDuvvavhHJrb3ANx70DG1CjwKkdW90O4Lf9g3UypF0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQB18rOIeux7Cv7AvFUWCaUzUMsm942ZkI9YtANdoqLGefjRd6rDCUza7c7mm94hFdOeTzXEZkOVpBCECsNVcab4=</c2pa:manifest></metadata></svg>

### Secret types

The `type` field tells Kubernetes what a Secret contains and enables validation. If you are unsure, use `Opaque`.

| Type | Use it for |
| :--- | :--- |
| `Opaque` (default) | Arbitrary key-value data such as passwords and API keys |
| `kubernetes.io/tls` | A TLS certificate and private key (`tls.crt`, `tls.key`) |
| `kubernetes.io/dockerconfigjson` | Credentials for pulling images from a private registry |
| `kubernetes.io/basic-auth` | Username and password pairs |
| `kubernetes.io/ssh-auth` | An SSH private key |

---

## 2. Creating a Secret

There are two common approaches: **imperative** (a command) and **declarative** (a YAML file).

> **Prerequisite:** a working cluster and `kubectl` configured to reach it. A local cluster such as `kind` or `minikube` is fine for Sections 1–7.

### 2.1 Imperative: from literal values

```bash
kubectl create secret generic app-secret \
  --from-literal=DB_Host=mysql \
  --from-literal=DB_User=root \
  --from-literal=DB_Password=password123
```

| Part | Meaning |
| :--- | :--- |
| `create secret generic` | Create a Secret of type `Opaque` |
| `app-secret` | The Secret's name |
| `--from-literal=KEY=VALUE` | One key-value pair; repeat for more |

> **Use demo values only.** `password123` is for learning. Also note that typing a real password in a command stores it in your shell history. For real credentials, prefer `--from-file` or `--from-env-file`.

### 2.2 Imperative: from a file

Create `db.env`:

```text
DB_Host=mysql
DB_User=root
DB_Password=password123
```

Create the Secret with **one key per line**:

```bash
kubectl create secret generic app-secret --from-env-file=db.env
```

Or store the **whole file as a single key** (the key is the file name):

```bash
kubectl create secret generic app-secret --from-file=db.env
```

> **Which one?** Use `--from-env-file` when the app expects separate environment variables. Use `--from-file` when the app expects a config file at a path.

### 2.3 Declarative: from a YAML file

Create `secret-data.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  DB_Host: mysql
  DB_User: root
  DB_Password: password123
```

```bash
kubectl apply -f secret-data.yaml
```

| Field | Meaning |
| :--- | :--- |
| `apiVersion: v1` | API version for core resources |
| `kind: Secret` | The resource type |
| `metadata.name` | The Secret's name |
| `type: Opaque` | A generic Secret |
| `stringData` | Plain-text values; Kubernetes encodes them for you |

**Alternative: the `data` field.** Values here must already be Base64-encoded:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  DB_Host: bXlzcWw=
  DB_User: cm9vdA==
  DB_Password: cGFzc3dvcmQxMjM=
```

Generate encoded values with `echo -n 'password123' | base64`. **Always use `-n`**; without it, a trailing newline becomes part of your password.

> **Note:** `stringData` is write-only. When you read the Secret back, its values appear under `data`, Base64-encoded.

> **Warning:** Do not commit Secret YAML files to Git, with either `stringData` or `data`. Base64 hides nothing. See [Best practices](#13-best-practices) for safer workflows.

---

## 3. Viewing and decoding a Secret

**List Secrets in the current namespace:**

```bash
kubectl get secrets
```

**Inspect one without revealing values:**

```bash
kubectl describe secret app-secret
```

```text
Name:         app-secret
Namespace:    default
Type:         Opaque

Data
====
DB_Host:      5 bytes
DB_Password:  11 bytes
DB_User:      4 bytes
```

`describe` shows key names and value *sizes*, never the values.

**Show the full object, including encoded values:**

```bash
kubectl get secret app-secret -o yaml
```

**Decode a single value:**

```bash
kubectl get secret app-secret \
  -o jsonpath='{.data.DB_Password}' | base64 --decode
```

**Decode every value at once:**

```bash
kubectl get secret app-secret \
  -o go-template='{{range $k, $v := .data}}{{$k}}={{$v | base64decode}}{{"\n"}}{{end}}'
```

> **Warning:** Decoded passwords appear in your terminal, scrollback and possibly logs. Avoid doing this on shared screens or shared machines.

---

## 4. Using a Secret in a Pod

Creating a Secret is only half the job. Your application must receive the values. There are three ways:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 570" width="100%" style="max-width:960px;height:auto;display:block;margin:1em auto" role="img" aria-labelledby="f3-t f3-d" xmlns:c2pa="http://c2pa.org/manifest"><title id="f3-t">How a Secret reaches a Pod</title><desc id="f3-d">A Secret with three keys is delivered into a container either as environment variables, using envFrom or secretKeyRef, or as files in a mounted volume.</desc><defs><linearGradient id="f3-hdr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#1e3a8a"/><stop offset="1" stop-color="#2563eb"/></linearGradient><filter id="f3-sh" x="-5%" y="-5%" width="110%" height="120%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.12"/></filter><marker id="f3-a-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#64748b"/></marker><marker id="f3-a-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#2563eb"/></marker><marker id="f3-a-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#7c3aed"/></marker><marker id="f3-a-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#16a34a"/></marker><marker id="f3-a-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#d97706"/></marker><marker id="f3-a-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#dc2626"/></marker></defs><rect width="960" height="570" rx="16" fill="#f8fafc"/><path d="M0 64 V16 A16 16 0 0 1 16 0 H944 A16 16 0 0 1 960 16 V64 Z" fill="url(#f3-hdr)"/><text x="32" y="30" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="22" font-weight="700" fill="#ffffff" text-anchor="start">How a Secret reaches a Pod</text><text x="32" y="50" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#bfdbfe" text-anchor="start">Environment variables or mounted files</text><rect x="40" y="110" width="260" height="290" rx="14" fill="#faf5ff" stroke="#c4b5fd" stroke-width="1.5" filter="url(#f3-sh)"/><circle cx="80" cy="148" r="20" fill="#7c3aed"/><path d="M74.4 144.0 v-3.0 a5.6000000000000005 5.6000000000000005 0 0 1 11.200000000000001 0 v3.0" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round"/><rect x="70.0" y="144.0" width="20" height="14.0" rx="2.4" fill="#ffffff"/><text x="112" y="146" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="19" font-weight="700" fill="#4c1d95" text-anchor="start">Secret</text><text x="112" y="166" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#475569" text-anchor="start">app-secret</text><rect x="60" y="190" width="220" height="40" rx="8" fill="#ffffff" stroke="#e9d5ff" stroke-width="1.5"/><circle cx="78.5" cy="210" r="4.84" fill="none" stroke="#7c3aed" stroke-width="3"/><path d="M83.34 210 H95.0 M91.04 210 v3.96 M95.0 210 v3.08" fill="none" stroke="#7c3aed" stroke-width="3" stroke-linecap="round"/><text x="110" y="215" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="14" font-weight="600" fill="#1e293b" text-anchor="start">DB_Host</text><rect x="60" y="240" width="220" height="40" rx="8" fill="#ffffff" stroke="#e9d5ff" stroke-width="1.5"/><circle cx="78.5" cy="260" r="4.84" fill="none" stroke="#7c3aed" stroke-width="3"/><path d="M83.34 260 H95.0 M91.04 260 v3.96 M95.0 260 v3.08" fill="none" stroke="#7c3aed" stroke-width="3" stroke-linecap="round"/><text x="110" y="265" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="14" font-weight="600" fill="#1e293b" text-anchor="start">DB_User</text><rect x="60" y="290" width="220" height="40" rx="8" fill="#ffffff" stroke="#e9d5ff" stroke-width="1.5"/><circle cx="78.5" cy="310" r="4.84" fill="none" stroke="#7c3aed" stroke-width="3"/><path d="M83.34 310 H95.0 M91.04 310 v3.96 M95.0 310 v3.08" fill="none" stroke="#7c3aed" stroke-width="3" stroke-linecap="round"/><text x="110" y="315" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="14" font-weight="600" fill="#1e293b" text-anchor="start">DB_Password</text><rect x="95.0" y="363.0" width="150" height="24" rx="12.0" fill="#ede9fe" stroke="#c4b5fd"/><text x="170" y="379.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#5b21b6" text-anchor="middle">type: Opaque</text><rect x="520" y="100" width="400" height="380" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f3-sh)"/><rect x="685.0" y="87.0" width="70" height="26" rx="13.0" fill="#2563eb" stroke="#2563eb"/><text x="720" y="104.5" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle">Pod</text><rect x="545" y="140" width="350" height="320" rx="12" fill="#ffffff" stroke="#e2e8f0" stroke-width="1.5"/><text x="720" y="168" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#334155" text-anchor="middle">Container</text><rect x="565" y="185" width="310" height="115" rx="10" fill="#eff6ff" stroke="#bfdbfe" stroke-width="1.5"/><text x="582" y="210" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="700" fill="#1e40af" text-anchor="start">Environment variables</text><text x="582" y="238" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">DB_User=root</text><text x="582" y="260" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">DB_Password=••••••••</text><text x="582" y="287" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start" font-style="italic">Read once, when the container starts</text><rect x="565" y="320" width="310" height="115" rx="10" fill="#f0fdf4" stroke="#bbf7d0" stroke-width="1.5"/><text x="582" y="345" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="700" fill="#166534" text-anchor="start">Mounted volume (files)</text><text x="582" y="372" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">/etc/secrets/DB_User</text><text x="582" y="394" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">/etc/secrets/DB_Password</text><text x="582" y="421" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start" font-style="italic">Refreshed automatically (eventually)</text><path d="M300 242 L565 242" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f3-a-blue)"/><rect x="315.0" y="229.0" width="190" height="26" rx="13.0" fill="#dbeafe" stroke="#93c5fd"/><text x="410" y="246.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#1e40af" text-anchor="middle">envFrom / secretKeyRef</text><path d="M300 377 L565 377" fill="none" stroke="#16a34a" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f3-a-green)"/><rect x="315.0" y="364.0" width="190" height="26" rx="13.0" fill="#dcfce7" stroke="#86efac"/><text x="410" y="381.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#166534" text-anchor="middle">volume + secretName</text><rect x="40" y="500" width="880" height="44" rx="10" fill="#fff7ed" stroke="#fdba74" stroke-width="1.5"/><text x="480" y="527" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#9a3412" text-anchor="middle">Tip: prefer volumes for highly sensitive values. Environment variables can leak into logs, crash dumps and debug output.</text><rect x="0.75" y="0.75" width="958.5" height="568.5" rx="16" fill="none" stroke="#cbd5e1" stroke-width="1.5"/><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo4YjhkZGEyNC1kM2Q5LTQyYTYtYjcyNi0yZDA2NDU0MjhmZmYAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaKfRIU4KKSixLkXH6aUi3JwAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDpkYmQ2NDIwMS04MDk1LTQxY2UtYjU4OC0xYzljMTNmMDgwNzVscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoJ57NtSouu5R8Wf03eYhYUQAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFgg4h7sLL6EgLO3yUJMOCb8uL+diR4uioEm09vgfQALheakZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaOTRsqydBXQI7jee/ldJYooAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYINgdOJUkWKYdP8dvM6xEVtMu4YsisWim8k17if+6V+JXZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GSLyZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjhiOGRkYTI0LWQzZDktNDJhNi1iNzI2LTJkMDY0NTQyOGZmZi9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOmRjNjQ1Nzc5LTkxZGQtNDI2NS05YjliLTBiYTM4OWZjNDMxOHJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCDiHuwsvoSAs7fJQkw4Jvy4v52JHi6KgSbT2+B9AAuF5qJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggFN4UNEOeHXlMpFLtq8jyeHNhjFPAaamitVAcAo3JVMOiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFgg99kw2Il2Xi6lf/9s57SZjZMtFOzxtnwZQJjHyXzCO9J0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQJBjZ8PWyd5mr/vKfL6CF9gWFmITvvzumfrIeNKn+q2Wa1xHoJ4E2dM0k9lgijk5v9vvseYZ8/WQxu51gQyt42g=</c2pa:manifest></metadata></svg>

> **Note:** The Pod and the Secret must be in the **same namespace**.

### 4.1 All keys as environment variables (`envFrom`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-envfrom
spec:
  containers:
  - name: webapp
    image: nginx:1.27
    envFrom:
    - secretRef:
        name: app-secret
```

Every key in `app-secret` becomes an environment variable (`DB_Host`, `DB_User`, `DB_Password`).

### 4.2 One key as an environment variable (`secretKeyRef`)

Use this when the app needs only one value, or needs a different variable name.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-single
spec:
  containers:
  - name: webapp
    image: nginx:1.27
    env:
    - name: DATABASE_PASSWORD        # name the app sees
      valueFrom:
        secretKeyRef:
          name: app-secret           # the Secret
          key: DB_Password           # the key inside it
```

You can mix sources. This container reads one value from a ConfigMap and one from a Secret:

```yaml
env:
- name: COUNT
  valueFrom:
    configMapKeyRef:
      name: info
      key: count
- name: USERNAME
  valueFrom:
    secretKeyRef:
      name: user
      key: name
```

### 4.3 As files in a volume

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-volume
spec:
  containers:
  - name: webapp
    image: nginx:1.27
    volumeMounts:
    - name: db-credentials
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: db-credentials
    secret:
      secretName: app-secret
      defaultMode: 0400              # owner read-only
```

Each key becomes a file: `/etc/secrets/DB_Host`, `/etc/secrets/DB_User`, `/etc/secrets/DB_Password`.

### 4.4 Verify it worked

```bash
kubectl apply -f pod-envfrom.yaml
kubectl exec webapp-envfrom -- printenv DB_User        # prints: root

kubectl apply -f pod-volume.yaml
kubectl exec webapp-volume -- cat /etc/secrets/DB_User # prints: root
```

### 4.5 Environment variables vs volumes

| | Environment variables | Secret volume |
| :--- | :--- | :--- |
| **How the app reads it** | `os.environ["DB_Password"]` | Reads a file |
| **Best for** | Apps built for env vars (12-factor style) | Apps that expect config or key files; large values |
| **Updates when the Secret changes** | **No**: restart the Pod | **Yes**, eventually (kubelet sync), except with `subPath` mounts |
| **Exposure risk** | Visible in process inspection, crash dumps, some debug tooling | Protected by file permissions (`defaultMode`) |

> **Tip:** For sensitive production workloads, prefer volumes. If you use environment variables, make sure your logging and error-reporting tools never dump the environment.

---

## 5. Base64 is not encryption

This is the most common misunderstanding about Secrets.

```bash
echo -n 'supersecret' | base64
# c3VwZXJzZWNyZXQ=

echo 'c3VwZXJzZWNyZXQ=' | base64 --decode
# supersecret
```

No key is needed to reverse Base64. It exists because the Kubernetes API uses JSON/YAML, which cannot carry raw bytes, not to hide anything.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 615" width="100%" style="max-width:960px;height:auto;display:block;margin:1em auto" role="img" aria-labelledby="f4-t f4-d" xmlns:c2pa="http://c2pa.org/manifest"><title id="f4-t">Base64 is not encryption</title><desc id="f4-d">Comparison: Base64 encoding turns supersecret into c3VwZXJzZWNyZXQ= and anyone can decode it. Encryption produces ciphertext that is only readable with the key.</desc><defs><linearGradient id="f4-hdr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#1e3a8a"/><stop offset="1" stop-color="#2563eb"/></linearGradient><filter id="f4-sh" x="-5%" y="-5%" width="110%" height="120%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.12"/></filter><marker id="f4-a-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#64748b"/></marker><marker id="f4-a-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#2563eb"/></marker><marker id="f4-a-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#7c3aed"/></marker><marker id="f4-a-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#16a34a"/></marker><marker id="f4-a-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#d97706"/></marker><marker id="f4-a-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#dc2626"/></marker></defs><rect width="960" height="615" rx="16" fill="#f8fafc"/><path d="M0 64 V16 A16 16 0 0 1 16 0 H944 A16 16 0 0 1 960 16 V64 Z" fill="url(#f4-hdr)"/><text x="32" y="30" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="22" font-weight="700" fill="#ffffff" text-anchor="start">Base64 is not encryption</text><text x="32" y="50" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#bfdbfe" text-anchor="start">Encoding is reversible by anyone; encryption needs a key</text><rect x="30" y="85" width="900" height="200" rx="16" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.5"/><rect x="35.0" y="72.0" width="270" height="26" rx="13.0" fill="#dc2626" stroke="#dc2626"/><text x="170" y="89.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#ffffff" text-anchor="middle">BASE64 ENCODING: NOT SECURE</text><rect x="60" y="135" width="210" height="80" rx="12" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5" filter="url(#f4-sh)"/><text x="165.0" y="161" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#64748b" text-anchor="middle">Original value</text><text x="165.0" y="192" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="16" font-weight="700" fill="#0f172a" text-anchor="middle">supersecret</text><rect x="375" y="135" width="210" height="80" rx="12" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5" filter="url(#f4-sh)"/><text x="480.0" y="161" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#64748b" text-anchor="middle">Shown by the Kubernetes API</text><text x="480.0" y="192" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="16" font-weight="700" fill="#0f172a" text-anchor="middle">c3VwZXJzZWNyZXQ=</text><rect x="690" y="135" width="210" height="80" rx="12" fill="#ffffff" stroke="#fca5a5" stroke-width="1.5" filter="url(#f4-sh)"/><text x="795.0" y="161" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#64748b" text-anchor="middle">Anyone can read it</text><text x="795.0" y="192" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="16" font-weight="700" fill="#b91c1c" text-anchor="middle">supersecret</text><path d="M270 185 L375 185" fill="none" stroke="#dc2626" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f4-a-red)"/><text x="322" y="172" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#991b1b" text-anchor="middle">encode</text><path d="M585 185 L690 185" fill="none" stroke="#dc2626" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f4-a-red)"/><text x="637" y="172" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#991b1b" text-anchor="middle">decode</text><text x="637" y="208" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#991b1b" text-anchor="middle">no key needed</text><text x="480" y="262" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#7f1d1d" text-anchor="middle">Base64 only changes how bytes are written. Anyone who can read the Secret can reverse it.</text><rect x="30" y="305" width="900" height="265" rx="16" fill="#f0fdf4" stroke="#86efac" stroke-width="1.5"/><rect x="30.0" y="292.0" width="280" height="26" rx="13.0" fill="#16a34a" stroke="#16a34a"/><text x="170" y="309.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#ffffff" text-anchor="middle">ENCRYPTION: NEEDS THE KEY</text><rect x="60" y="380" width="210" height="80" rx="12" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5" filter="url(#f4-sh)"/><text x="165.0" y="406" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#64748b" text-anchor="middle">Original value</text><text x="165.0" y="437" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="16" font-weight="700" fill="#0f172a" text-anchor="middle">supersecret</text><rect x="375" y="365" width="260" height="110" rx="12" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5" filter="url(#f4-sh)"/><text x="505" y="392" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#64748b" text-anchor="middle">Stored in etcd</text><text x="505" y="424" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="700" fill="#0f172a" text-anchor="middle">k8s:enc:secretbox:v1:key1:</text><text x="505" y="450" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="middle">+ unreadable ciphertext</text><path d="M270 420 L375 420" fill="none" stroke="#16a34a" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f4-a-green)"/><text x="322" y="407" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#166534" text-anchor="middle">encrypt</text><text x="322" y="440" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#166534" text-anchor="middle">uses the key</text><path d="M635 420 L670 420" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><path d="M670 420 L670 375 L700 375" fill="none" stroke="#16a34a" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f4-a-green)"/><path d="M670 420 L670 500 L700 500" fill="none" stroke="#dc2626" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f4-a-red)"/><rect x="700" y="340" width="200" height="70" rx="12" fill="#ffffff" stroke="#86efac" stroke-width="1.5" filter="url(#f4-sh)"/><text x="800" y="362" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#166534" text-anchor="middle">With the key</text><text x="800" y="392" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="15" font-weight="700" fill="#0f172a" text-anchor="middle">supersecret</text><rect x="700" y="465" width="200" height="70" rx="12" fill="#ffffff" stroke="#fca5a5" stroke-width="1.5" filter="url(#f4-sh)"/><text x="800" y="487" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#991b1b" text-anchor="middle">Without the key</text><text x="800" y="517" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="15" font-weight="700" fill="#991b1b" text-anchor="middle">unreadable bytes</text><text x="480" y="594" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#475569" text-anchor="middle">Encryption at rest protects etcd and its backups. RBAC still decides who can read Secrets through the API.</text><rect x="0.75" y="0.75" width="958.5" height="613.5" rx="16" fill="none" stroke="#cbd5e1" stroke-width="1.5"/><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTpmYTRmMDZhMC05ZWU1LTQxODMtYjVjYy03ZTQzMmNmODljZWQAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaJ/uVZ6VTlSWDStRNxnRrwgAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDpjZjViYmUzNi1lZGI3LTQ0YTAtODEwZS1mNjc4MTAxN2E0NjlscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoqw7nHriUyjPCyzMsqtCXTwAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFgg3js+G0dwesP/YMOwsutIw+De2enmuZa9XT42uGDiOC+kZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaMrw3WVDrjHLyPBruZTDx4MAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIHiAWaaKQLbyoM9f3eSBsS+5I2+isF2mv+VXvODdsK6YZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GSWTZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOmZhNGYwNmEwLTllZTUtNDE4My1iNWNjLTdlNDMyY2Y4OWNlZC9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjY0NDllZDhkLTYzNzAtNDhjOS1hNzQ0LWIwOWRmMjBjYzI1ZnJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCDeOz4bR3B6w/9gw7Cy60jD4N7Z6ea5lr1dPja4YOI4L6JjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFgg9Hadi/H6AcOI3A51JJ+OQwpR1E1xnuoNCIslltp5ER2iY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFgg7Tc9r7zt9MiimCh+N73RGU4DQu6CcQ1Ka2+z9az7P/F0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQEOz+dPwSye92A0Kv7KAT3w1Q3SXYkVALqQLylePy4hIAtXbxopgZp9q4OzlubBmF9NLJ0Q3dCA0/9+Tf38us/0=</c2pa:manifest></metadata></svg>

Three separate mechanisms protect Secrets. None replaces the others:

| Mechanism | What it protects against |
| :--- | :--- |
| **Base64 encoding** | Nothing. It only changes representation |
| **RBAC** | Unauthorized users reading Secrets through the Kubernetes API |
| **Encryption at rest** | Someone reading Secret data directly from `etcd` or an `etcd` backup |

---

## 6. Controlling access with RBAC

Anyone allowed to `get`, `list` or `watch` Secrets can read their values. Note that **`list` also returns values**. Grant access narrowly.

This Role allows reading only one named Secret:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: read-app-secret
  namespace: default
rules:
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["app-secret"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-app-secret-binding
  namespace: default
subjects:
- kind: ServiceAccount
  name: webapp-sa
  namespace: default
roleRef:
  kind: Role
  name: read-app-secret
  apiGroup: rbac.authorization.k8s.io
```

Check what an identity can do:

```bash
kubectl auth can-i get secret/app-secret \
  --as=system:serviceaccount:default:webapp-sa
```

> **Note:** Anyone who can create a Pod in a namespace can mount any Secret in that namespace. Treat "can create Pods" as "can read Secrets".

---

## 7. Encryption at rest: how Secrets are stored in etcd

**Encryption at rest** protects data while it sits on disk. In Kubernetes, the API server stores every object, including Secrets, in `etcd`. Without encryption at rest, anyone who can read `etcd` or an `etcd` backup can read your Secrets.

Secrets are stored under this key pattern:

```text
/registry/secrets/<namespace>/<name>
```

For example: `/registry/secrets/default/my-secret`.

> **Why this matters:** `etcd` stores Secret values as raw bytes. Base64 is only how the API *presents* them, so the data in `etcd` is readable without any decoding.

### Write and read paths

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as kube-apiserver
    participant E as etcd

    U->>A: Create Secret (authenticated, RBAC-checked)
    A->>A: Encrypt using the first provider in the config
    A->>E: Store ciphertext
    U->>A: Get Secret
    A->>E: Read
    E-->>A: Ciphertext
    A->>A: Decrypt using the matching provider
    A-->>U: Secret (values Base64 in JSON/YAML)
```

### Inspect a Secret in etcd (test clusters only)

Create a test Secret:

```bash
kubectl create secret generic my-secret --from-literal=key1=supersecret
```

On a **kubeadm control-plane node**, read it directly from `etcd`:

```bash
sudo ETCDCTL_API=3 etcdctl get /registry/secrets/default/my-secret \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  | hexdump -C | head -n 20
```

If `etcdctl` is not installed on the node, run it inside the etcd Pod instead (certificate paths are the same inside the Pod):

```bash
kubectl -n kube-system exec etcd-<node-name> -- etcdctl get \
  /registry/secrets/default/my-secret \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key
```

**Without encryption**, you will see your value in readable form in the right-hand column:

```text
00000000  2f 72 65 67 69 73 74 72  79 2f 73 65 63 72 65 74  |/registry/secret|
...
000000a0  ...  73 75 70 65 72 73 65 63  72 65 74  |...supersecret|
```

> **Warning:** Paths, endpoints and certificates vary by cluster. Run this only in a test or authorized administrative environment. Direct `etcd` access bypasses RBAC. [Section 8](#8-certificates-and-keys-who-needs-what) explains each certificate and why a client certificate is used here instead of the server key.

---

## 8. Certificates and keys: who needs what

Three different things get called "certs" or "keys" around etcd. They solve different problems, live in different places and expire differently. Mixing them up is a common cause of outages and security gaps.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 690" width="100%" style="max-width:960px;height:auto;display:block;margin:1em auto" role="img" aria-labelledby="f5-t f5-d" xmlns:c2pa="http://c2pa.org/manifest"><title id="f5-t">Certificates and keys: who needs what</title><desc id="f5-d">The etcd CA signs the etcd server, peer and healthcheck certificates and the apiserver-etcd-client certificate used by kube-apiserver. The encryption key is separate and is not a certificate. Application certificates are issued by cert-manager into kubernetes.io/tls Secrets.</desc><defs><linearGradient id="f5-hdr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#1e3a8a"/><stop offset="1" stop-color="#2563eb"/></linearGradient><filter id="f5-sh" x="-5%" y="-5%" width="110%" height="120%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.12"/></filter><marker id="f5-a-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#64748b"/></marker><marker id="f5-a-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#2563eb"/></marker><marker id="f5-a-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#7c3aed"/></marker><marker id="f5-a-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#16a34a"/></marker><marker id="f5-a-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#d97706"/></marker><marker id="f5-a-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#dc2626"/></marker></defs><rect width="960" height="690" rx="16" fill="#f8fafc"/><path d="M0 64 V16 A16 16 0 0 1 16 0 H944 A16 16 0 0 1 960 16 V64 Z" fill="url(#f5-hdr)"/><text x="32" y="30" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="22" font-weight="700" fill="#ffffff" text-anchor="start">Certificates and keys: who needs what</text><text x="32" y="50" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#bfdbfe" text-anchor="start">etcd TLS, encryption-at-rest key, application certificates</text><rect x="30" y="80" width="900" height="435" rx="16" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5"/><text x="50" y="108" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#334155" text-anchor="start">Control-plane node</text><text x="50" y="128" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">/etc/kubernetes/pki</text><rect x="400" y="95" width="240" height="80" rx="12" fill="#eff6ff" stroke="#2563eb" stroke-width="2" filter="url(#f5-sh)"/><rect x="417.0" y="123.6" width="30" height="22.8" rx="3" fill="none" stroke="#2563eb" stroke-width="2.5"/><path d="M422.4 130.8 h15.0 M422.4 136.8 h9.0" stroke="#2563eb" stroke-width="2.5" stroke-linecap="round"/><circle cx="440.4" cy="139.8" r="4.5" fill="#2563eb"/><text x="462" y="124" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#1e3a8a" text-anchor="start">etcd CA</text><text x="462" y="144" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#475569" text-anchor="start">ca.crt (public)</text><text x="462" y="162" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="700" fill="#b91c1c" text-anchor="start">ca.key (crown jewel)</text><path d="M440 175 L440 205 L220 205 L220 235" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f5-a-blue)"/><path d="M600 175 L600 205 L740 205 L740 235" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f5-a-blue)"/><rect x="299.0" y="194.0" width="62" height="22" rx="11.0" fill="#dbeafe" stroke="#93c5fd"/><text x="330" y="209.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#1e40af" text-anchor="middle">signs</text><rect x="639.0" y="194.0" width="62" height="22" rx="11.0" fill="#dbeafe" stroke="#93c5fd"/><text x="670" y="209.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#1e40af" text-anchor="middle">signs</text><rect x="50" y="235" width="340" height="255" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f5-sh)"/><text x="70" y="262" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="17" font-weight="700" fill="#1e3a8a" text-anchor="start">etcd</text><text x="70" y="280" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#475569" text-anchor="start">clients on :2379, member traffic on :2380</text><rect x="66" y="295" width="308" height="48" rx="8" fill="#ffffff" stroke="#bfdbfe" stroke-width="1.5"/><text x="80" y="315" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="700" fill="#1e293b" text-anchor="start">server.crt / server.key</text><text x="80" y="333" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">etcd proves its identity to clients</text><rect x="66" y="353" width="308" height="48" rx="8" fill="#ffffff" stroke="#bfdbfe" stroke-width="1.5"/><text x="80" y="373" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="700" fill="#1e293b" text-anchor="start">peer.crt / peer.key</text><text x="80" y="391" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">etcd members trust each other</text><rect x="66" y="411" width="308" height="48" rx="8" fill="#ffffff" stroke="#bfdbfe" stroke-width="1.5"/><text x="80" y="431" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="700" fill="#1e293b" text-anchor="start">healthcheck-client.crt / .key</text><text x="80" y="449" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">liveness probe; handy for etcdctl</text><rect x="570" y="235" width="340" height="135" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f5-sh)"/><text x="590" y="262" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="17" font-weight="700" fill="#1e3a8a" text-anchor="start">kube-apiserver</text><text x="590" y="280" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#475569" text-anchor="start">the only component that talks to etcd</text><rect x="586" y="295" width="308" height="48" rx="8" fill="#ffffff" stroke="#bfdbfe" stroke-width="1.5"/><text x="600" y="315" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="700" fill="#1e293b" text-anchor="start">apiserver-etcd-client.crt / .key</text><text x="600" y="333" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">its identity when it calls etcd</text><path d="M570 319 L390 319" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f5-a-blue)"/><rect x="430.0" y="307.0" width="100" height="24" rx="12.0" fill="#dbeafe" stroke="#93c5fd"/><text x="480" y="323.2" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="600" fill="#1e40af" text-anchor="middle">mutual TLS</text><rect x="570" y="395" width="340" height="95" rx="14" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.5" filter="url(#f5-sh)"/><circle cx="602" cy="440" r="20" fill="#d97706"/><circle cx="596.5" cy="440" r="4.84" fill="none" stroke="#ffffff" stroke-width="3"/><path d="M601.34 440 H613.0 M609.04 440 v3.96 M613.0 440 v3.08" fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round"/><text x="634" y="432" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="13" font-weight="700" fill="#92400e" text-anchor="start">encryption-config.yaml</text><text x="634" y="452" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#78350f" text-anchor="start">secretbox key, or a KMS socket</text><text x="634" y="470" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#78350f" text-anchor="start">protects data at rest, not the network</text><path d="M620 395 L620 370" fill="none" stroke="#d97706" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f5-a-amber)"/><rect x="725.0" y="384.0" width="150" height="22" rx="11.0" fill="#d97706" stroke="#d97706"/><text x="800" y="398.9" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#ffffff" text-anchor="middle">NOT A CERTIFICATE</text><rect x="30" y="535" width="900" height="135" rx="16" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5"/><text x="50" y="562" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#334155" text-anchor="start">Your application</text><text x="190" y="562" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">workload certificates, separate from the control-plane PKI</text><rect x="60" y="585" width="230" height="70" rx="10" fill="#f0fdf4" stroke="#86efac" stroke-width="1.5"/><rect x="76.0" y="610.88" width="24" height="18.240000000000002" rx="3" fill="none" stroke="#16a34a" stroke-width="2.5"/><path d="M80.32 616.64 h12.0 M80.32 621.44 h7.199999999999999" stroke="#16a34a" stroke-width="2.5" stroke-linecap="round"/><circle cx="94.72" cy="623.84" r="3.5999999999999996" fill="#16a34a"/><text x="112" y="613" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="700" fill="#166534" text-anchor="start">cert-manager + CA</text><text x="112" y="633" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="400" fill="#475569" text-anchor="start">Let's Encrypt, private CA, Vault</text><rect x="365" y="585" width="260" height="70" rx="10" fill="#faf5ff" stroke="#c4b5fd" stroke-width="1.5"/><circle cx="393" cy="620" r="16" fill="#7c3aed"/><path d="M388.52 616.8 v-2.4 a4.48 4.48 0 0 1 8.96 0 v2.4" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round"/><rect x="385.0" y="616.8" width="16" height="11.2" rx="1.92" fill="#ffffff"/><text x="420" y="613" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="700" fill="#4c1d95" text-anchor="start">Secret kubernetes.io/tls</text><text x="420" y="633" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="12" font-weight="400" fill="#475569" text-anchor="start">tls.crt + tls.key</text><rect x="700" y="585" width="200" height="70" rx="10" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5"/><text x="800" y="617" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="14" font-weight="700" fill="#1e3a8a" text-anchor="middle">Ingress / Pod</text><text x="800" y="637" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#475569" text-anchor="middle">HTTPS or mTLS</text><path d="M290 620 L365 620" fill="none" stroke="#16a34a" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f5-a-green)"/><path d="M625 620 L700 620" fill="none" stroke="#16a34a" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f5-a-green)"/><rect x="0.75" y="0.75" width="958.5" height="688.5" rx="16" fill="none" stroke="#cbd5e1" stroke-width="1.5"/><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTplMGQwMmMzNy1jYTU3LTQzN2EtOTEzMi05NTM2YjVjZDZkNDcAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaMkAzaA/DfutyLRCtAD8uKIAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDo0ZmFhZmJmNC04YjEyLTRkMzktYmRlNC1iZGYzOTg0ODI5ZjBscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNoSuaV+nDfwryWRxN9dLwVXwAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFgg6Mu0ee0zOUByQYb5FnQ4uOpq3QDL0ew+mD8gpMSopjOkZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaPwwNYZ4S7iXYiT6OHlN3tgAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIAi7UmHVIrpSvS3hO2vwO5wRomTXLJtfbZGvfeO9ObdzZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GTNBZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOmUwZDAyYzM3LWNhNTctNDM3YS05MTMyLTk1MzZiNWNkNmQ0Ny9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjk3NTRiZTJmLWEwZTItNDEzZS05Mjg5LTdkN2E2OTQ4Njk3NXJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCDoy7R57TM5QHJBhvkWdDi46mrdAMvR7D6YPyCkxKimM6JjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggHn9jYa4l8Nvg3rUbQc52PBcqPEPQGu9tWNcqlWhyPiaiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggYUwG+ayFJpcXK5Qw+L4q1l0Hf63Rn563tldO6J10E/J0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQPOsswDULi7n93TGDkmGFNkfZdZSfi332dlyTKKe7QtvQdbf+A7xPzyScfroxJoBxJtGbKR3YlxVzQMFaNeLU64=</c2pa:manifest></metadata></svg>

| | **A. etcd and API server TLS certificates** | **B. Encryption-at-rest key** | **C. Application certificates** |
| :--- | :--- | :--- | :--- |
| **What it is** | X.509 certificates and private keys issued by a CA | A random symmetric key, or a key held in a KMS | An X.509 certificate and private key for your workload |
| **Protects** | Data **in transit**, and *who may connect* to etcd | Data **at rest** in etcd and its backups | Your app's HTTPS or mTLS traffic |
| **Used by** | etcd, kube-apiserver, `etcdctl` | kube-apiserver only | Your Pods, Ingress, service mesh |
| **Expires?** | Yes. kubeadm leaf certificates last 1 year by default; CAs 10 years | No. You rotate it on your own schedule | Yes. Set by the issuer (for example 90 days with Let's Encrypt) |
| **Lives in** | `/etc/kubernetes/pki` on control-plane nodes | `encryption-config.yaml` on the control plane, or an external KMS | A `kubernetes.io/tls` Secret, ideally managed by cert-manager |
| **If you lose it** | Reissue (`kubeadm certs renew`) | Encrypted data is **unrecoverable** | Reissue from the CA |

> **The key idea:** TLS certificates guard the *door*; the encryption key guards the *safe*. Neither replaces the other. A stolen etcd snapshot bypasses TLS completely, and encryption alone does not stop a stranger from connecting to etcd.

### 8.1 Certificates for etcd and the API server

A kubeadm cluster uses **two separate CAs**: the **etcd CA**, which signs everything etcd-related, and the **cluster CA**, which signs the API server and kubelet certificates. The etcd files are:

| File (under `/etc/kubernetes/pki/`) | Purpose | Sensitive part |
| :--- | :--- | :--- |
| `etcd/ca.crt`, `etcd/ca.key` | The etcd CA: trust anchor and signing key for all etcd certificates | `ca.key` is a **crown jewel** |
| `etcd/server.crt`, `etcd/server.key` | etcd's identity when clients connect (port 2379) | `server.key` |
| `etcd/peer.crt`, `etcd/peer.key` | etcd members authenticate each other (port 2380, matters in multi-node etcd) | `peer.key` |
| `etcd/healthcheck-client.crt`, `.key` | Client identity used by etcd's liveness probe; also convenient for `etcdctl` | the `.key` |
| `apiserver-etcd-client.crt`, `.key` | The identity kube-apiserver presents when it calls etcd | the `.key` |

**How the connection is protected.** etcd runs with client-certificate authentication. Both sides present a certificate signed by the etcd CA (**mutual TLS**), so the traffic is encrypted and only holders of a valid client certificate can connect.

> **Important:** etcd has no per-user permissions here. **Any client certificate signed by the etcd CA can read and write everything in etcd, including every Secret.** Treat the etcd CA key and every etcd client key like cluster-admin credentials.

> **External etcd?** If etcd runs on its own hosts, the certificate files live on those hosts, and the API server is pointed at its client certificate with `--etcd-cafile`, `--etcd-certfile` and `--etcd-keyfile`.

**Inspect and monitor them:**

```bash
sudo ls -l /etc/kubernetes/pki/etcd/

# Who issued this certificate, and until when is it valid?
sudo openssl x509 -in /etc/kubernetes/pki/etcd/server.crt \
  -noout -subject -issuer -dates

# Expiry of every kubeadm-managed certificate
sudo kubeadm certs check-expiration
```

**Renew them** before they expire (kubeadm also renews them automatically during `kubeadm upgrade`):

```bash
sudo kubeadm certs renew all
```

Afterwards, restart the control-plane static Pods so the components load the new files. `kubeadm certs renew` does not renew the CAs.

### 8.2 The encryption-at-rest key is not a certificate

The key from [Section 9](#9-enabling-encryption-at-rest) has nothing to do with the TLS certificates above:

- It is a **random symmetric key** (or a reference to one in a KMS). There is no CA, no chain of trust and **no expiry date**. Whoever holds it can decrypt.
- It is used by **kube-apiserver only**. etcd never sees it. etcd just stores ciphertext.
- You cannot reuse etcd's TLS certificates for it, and renewing TLS certificates does not rotate it.
- **With a KMS** ([Section 10](#10-going-further-kms-v2-and-external-key-management)), the key never leaves the KMS. The API server talks to a local plugin over a Unix socket, and the plugin authenticates to the cloud KMS with IAM or workload identity, not with etcd certificates.

Because it has no expiry, nothing will warn you about it. Put its rotation in your calendar ([Section 12](#12-rotating-encryption-keys)).

### 8.3 Certificates for your applications

Your own workloads (a web app serving HTTPS, services using mTLS) need certificates too. They are completely separate from the control-plane PKI above.

First, know which part is secret:

| Piece | Secret? | Where it can live |
| :--- | :--- | :--- |
| Certificate (`tls.crt`) | No, it is public | Secret or ConfigMap |
| CA bundle (`ca.crt`) used to verify others | No, it is public | ConfigMap is fine |
| **Private key (`tls.key`)** | **Yes** | **Secret only** (or an external secret manager) |

**Store a TLS certificate as a Secret.** For a lab, create a short-lived self-signed certificate first (needs OpenSSL 1.1.1 or newer):

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=myapp.example.com" \
  -addext "subjectAltName=DNS:myapp.example.com"

kubectl create secret tls myapp-tls --cert=tls.crt --key=tls.key
```

**Use it in an Ingress:**

```yaml
spec:
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
```

**Or mount it into a Pod** (for mTLS or apps that terminate TLS themselves):

```yaml
volumeMounts:
- name: tls
  mountPath: /etc/tls
  readOnly: true
volumes:
- name: tls
  secret:
    secretName: myapp-tls
    defaultMode: 0400
```

**Inspect what you have:**

```bash
kubectl get secret myapp-tls -o jsonpath='{.data.tls\.crt}' \
  | base64 --decode | openssl x509 -noout -subject -issuer -dates
```

**Automate issuing and renewal with cert-manager.** Manual certificates expire silently and cause outages. [cert-manager](https://cert-manager.io/docs/) requests certificates from Let's Encrypt, an internal CA or Vault, stores them in a Secret and renews them before expiry:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: myapp
spec:
  secretName: myapp-tls          # cert-manager creates and renews this Secret
  dnsNames:
  - myapp.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

> **Renewal needs a reload.** A mounted certificate file updates automatically, but your application must reload it (or you must restart the Pod). Environment variables never update.

For service-to-service mTLS at scale, a service mesh (such as Istio or Linkerd) can issue short-lived certificates to every workload automatically.

Because application private keys live in Secrets, they are protected by exactly the controls in this guide: RBAC ([Section 6](#6-controlling-access-with-rbac)) and encryption at rest ([Section 9](#9-enabling-encryption-at-rest)).

### 8.4 Storing certificates and keys safely

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 590" width="100%" style="max-width:960px;height:auto;display:block;margin:1em auto" role="img" aria-labelledby="f6-t f6-d" xmlns:c2pa="http://c2pa.org/manifest"><title id="f6-t">Where to keep certificates and keys</title><desc id="f6-d">Six kinds of material ranked by risk: CA private keys, the encryption-at-rest key and etcd snapshots are critical; leaf and application private keys are high; certificates and CA bundles are low risk.</desc><defs><linearGradient id="f6-hdr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#1e3a8a"/><stop offset="1" stop-color="#2563eb"/></linearGradient><filter id="f6-sh" x="-5%" y="-5%" width="110%" height="120%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.12"/></filter><marker id="f6-a-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#64748b"/></marker><marker id="f6-a-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#2563eb"/></marker><marker id="f6-a-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#7c3aed"/></marker><marker id="f6-a-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#16a34a"/></marker><marker id="f6-a-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#d97706"/></marker><marker id="f6-a-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#dc2626"/></marker></defs><rect width="960" height="590" rx="16" fill="#f8fafc"/><path d="M0 64 V16 A16 16 0 0 1 16 0 H944 A16 16 0 0 1 960 16 V64 Z" fill="url(#f6-hdr)"/><text x="32" y="30" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="22" font-weight="700" fill="#ffffff" text-anchor="start">Where to keep certificates and keys</text><text x="32" y="50" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#bfdbfe" text-anchor="start">Match the protection to the damage a leak would cause</text><text x="52" y="97" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#64748b" text-anchor="start">MATERIAL</text><text x="400" y="97" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#64748b" text-anchor="middle">RISK</text><text x="470" y="97" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#64748b" text-anchor="start">WHERE TO KEEP IT</text><rect x="30" y="110" width="900" height="66" rx="12" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.5"/><rect x="30" y="110" width="9" height="66" rx="4" fill="#dc2626"/><text x="56" y="138" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">CA private keys</text><text x="56" y="158" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">etcd/ca.key, ca.key</text><rect x="354.0" y="131.0" width="92" height="24" rx="12.0" fill="#dc2626" stroke="#dc2626"/><text x="400" y="146.8" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#ffffff" text-anchor="middle">CRITICAL</text><text x="470" y="138" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">Offline or external CA. If kept on the node:</text><text x="470" y="158" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">root only, mode 0600, never copied to laptops.</text><rect x="30" y="186" width="900" height="66" rx="12" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.5"/><rect x="30" y="186" width="9" height="66" rx="4" fill="#dc2626"/><text x="56" y="214" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Encryption-at-rest key</text><text x="56" y="234" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">secretbox key in encryption-config.yaml</text><rect x="354.0" y="207.0" width="92" height="24" rx="12.0" fill="#dc2626" stroke="#dc2626"/><text x="400" y="222.8" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#ffffff" text-anchor="middle">CRITICAL</text><text x="470" y="214" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">Root-only 0600 plus a sealed backup kept apart</text><text x="470" y="234" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">from etcd backups, or move the key into a KMS.</text><rect x="30" y="262" width="900" height="66" rx="12" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.5"/><rect x="30" y="262" width="9" height="66" rx="4" fill="#dc2626"/><text x="56" y="290" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">etcd snapshots and backups</text><text x="56" y="310" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">contain every Secret</text><rect x="354.0" y="283.0" width="92" height="24" rx="12.0" fill="#dc2626" stroke="#dc2626"/><text x="400" y="298.9" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#ffffff" text-anchor="middle">CRITICAL</text><text x="470" y="290" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">Encrypted storage off the node, strict access,</text><text x="470" y="310" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">and a retention policy.</text><rect x="30" y="338" width="900" height="66" rx="12" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.5"/><rect x="30" y="338" width="9" height="66" rx="4" fill="#d97706"/><text x="56" y="366" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Leaf private keys</text><text x="56" y="386" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">server, peer and client .key files</text><rect x="354.0" y="359.0" width="92" height="24" rx="12.0" fill="#d97706" stroke="#d97706"/><text x="400" y="374.9" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#ffffff" text-anchor="middle">HIGH</text><text x="470" y="366" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">root:root, mode 0600, control-plane nodes only.</text><text x="470" y="386" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">Renew before expiry.</text><rect x="30" y="414" width="900" height="66" rx="12" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.5"/><rect x="30" y="414" width="9" height="66" rx="4" fill="#d97706"/><text x="56" y="442" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Application private keys</text><text x="56" y="462" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">tls.key of your workloads</text><rect x="354.0" y="435.0" width="92" height="24" rx="12.0" fill="#d97706" stroke="#d97706"/><text x="400" y="450.9" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#ffffff" text-anchor="middle">HIGH</text><text x="470" y="442" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">Kubernetes Secret (RBAC + encryption at rest)</text><text x="470" y="462" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">or a secret manager; issue with cert-manager.</text><rect x="30" y="490" width="900" height="66" rx="12" fill="#f0fdf4" stroke="#86efac" stroke-width="1.5"/><rect x="30" y="490" width="9" height="66" rx="4" fill="#16a34a"/><text x="56" y="518" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Certificates and CA bundles</text><text x="56" y="538" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="12" font-weight="400" fill="#64748b" text-anchor="start">*.crt, ca.crt</text><rect x="354.0" y="511.0" width="92" height="24" rx="12.0" fill="#16a34a" stroke="#16a34a"/><text x="400" y="526.9" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#ffffff" text-anchor="middle">LOW</text><text x="470" y="518" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">Public data. A ConfigMap or readable files</text><text x="470" y="538" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#1e293b" text-anchor="start">(mode 0644) are fine.</text><rect x="0.75" y="0.75" width="958.5" height="588.5" rx="16" fill="none" stroke="#cbd5e1" stroke-width="1.5"/><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYToyYjU5MTM3Ni00OWQ1LTRjOGEtOTllZi1kNmQ4NjdkMzJmNTAAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaNo4DZQX0r4TmJyMAt4iBEMAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDo2NmVjMWZkNS1jNjEzLTRlNzEtYTkwNi05OGEzYTQ3Mzk3ZmNscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNocYnnBKndOYFIGh1q79S/XwAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggGJl6BmEe9EQ+ybqdqwFoLieNnEnNQwtZz4RLCmCPRB2kZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaIjMzxLOrsetf5GUvbGiAbIAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYINLdGJwylGEt29s+5LD88PIPf9hAmglznUGLwzCz+urCZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GSwdZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjJiNTkxMzc2LTQ5ZDUtNGM4YS05OWVmLWQ2ZDg2N2QzMmY1MC9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOmFjNWY3NTNjLThkN2UtNDZlZS1iOWE3LWI0ODM3MzJhYjg2M3JjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCAYmXoGYR70RD7Jup2rAWguJ42cSc1DC1nPhEsKYI9EHaJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFgggNAPePYaH0C+9G7yT61eaEbXKMFD5j2aVm9lCP++FReiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggmDdl5d5yJNbHBtS8dqkW6MilAlCfY/aOguiPDQKFdpx0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQDaUpm1WNZNm4wtcQdhbFvH+/V2Lt/JrqhhufqRj8hS1pE9yHeCkUdKDzTaozGSwQuuf9bYzYUC1bTuMJ9RnVKg=</c2pa:manifest></metadata></svg>

| Material | Store it | Never |
| :--- | :--- | :--- |
| **CA private keys** (`etcd/ca.key`, `ca.key`) | Offline (encrypted media or a vault) once the cluster is bootstrapped, or use kubeadm's external CA mode so the key never sits on the cluster. If kept on a node: root only, mode `0600` | Copy to laptops, tickets, chat or Git |
| **Encryption-at-rest key** | Root-only `0600` file on each control-plane node, plus a sealed backup in a vault. Better: a KMS or HSM with least-privilege IAM and deletion protection | Keep in the same bucket or backup as etcd snapshots |
| **etcd snapshots** | Encrypted storage off the node, restricted access, a retention policy | Leave them world-readable or only on the node's own disk |
| **Leaf private keys** (server, peer, client) | `root:root`, mode `0600`, control-plane nodes only | Copy to workstations or CI systems |
| **Application private keys** | Kubernetes Secret (RBAC + encryption at rest), a secret manager, or cert-manager | Bake into images, commit to Git, put in ConfigMaps |
| **Certificates and CA bundles** | Anywhere readable (mode `0644`), ConfigMap is fine | Nothing to hide, but do keep them current |

**Audit file permissions on a control-plane node:**

```bash
# Every private key should print: 600 root:root
sudo find /etc/kubernetes/pki -name '*.key' \
  -exec stat -c '%a %U:%G %n' {} \;

sudo stat -c '%a %U:%G %n' /etc/kubernetes/enc/encryption-config.yaml
```

**Back up etcd, then protect the backup:**

```bash
sudo ETCDCTL_API=3 etcdctl snapshot save /secure/etcd-$(date +%F).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key
```

A snapshot contains **every Secret in the cluster**, including application private keys, and plaintext ones if encryption at rest was not on when it was taken. Encrypt it, move it off the node, and store it away from the encryption key.

**Rules of thumb:**

1. Public material is public; private keys are mode `0600`, readable by root only.
2. **Keys and the data they protect travel separately.** Never store the encryption key next to the backups.
3. Fewer copies is safer. Each extra copy of a CA or encryption key is another thing to lose.
4. Short lifetimes limit damage. Renew certificates on a schedule and monitor expiry.
5. If a CA key leaks, rotating one leaf certificate is not enough. Plan to replace the whole CA.
6. Encrypting control-plane disks (for example with LUKS) is a useful extra layer against stolen disks, but it does not protect a running, compromised node.

---

## 9. Enabling encryption at rest

> **Which environment are you in?**
>
> - **Managed Kubernetes (EKS, GKE, AKS, etc.):** you cannot edit the API server. Enable the provider's feature instead (for example, envelope encryption with a cloud KMS key) and skip to [Section 11](#11-encrypting-secrets-that-already-exist). Check your provider's documentation.
> - **Self-managed or kubeadm:** follow the steps below.
> - **Local test cluster (kind, minikube):** these steps work but are involved. Use a disposable cluster.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 550" width="100%" style="max-width:960px;height:auto;display:block;margin:1em auto" role="img" aria-labelledby="f7-t f7-d" xmlns:c2pa="http://c2pa.org/manifest"><title id="f7-t">Enabling encryption at rest: 8 steps</title><desc id="f7-d">Eight steps: check config, generate key, write config, wire up the API server, verify the API server, test a new Secret, re-encrypt old data, remove the identity fallback.</desc><defs><linearGradient id="f7-hdr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#1e3a8a"/><stop offset="1" stop-color="#2563eb"/></linearGradient><filter id="f7-sh" x="-5%" y="-5%" width="110%" height="120%"><feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.12"/></filter><marker id="f7-a-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#64748b"/></marker><marker id="f7-a-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#2563eb"/></marker><marker id="f7-a-purple" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#7c3aed"/></marker><marker id="f7-a-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#16a34a"/></marker><marker id="f7-a-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#d97706"/></marker><marker id="f7-a-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#dc2626"/></marker></defs><rect width="960" height="550" rx="16" fill="#f8fafc"/><path d="M0 64 V16 A16 16 0 0 1 16 0 H944 A16 16 0 0 1 960 16 V64 Z" fill="url(#f7-hdr)"/><text x="32" y="30" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="22" font-weight="700" fill="#ffffff" text-anchor="start">Enabling encryption at rest: 8 steps</text><text x="32" y="50" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#bfdbfe" text-anchor="start">Prepare, apply, then verify and migrate</text><rect x="40" y="100" width="190" height="150" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="72" cy="134" r="16" fill="#2563eb"/><text x="72" y="140" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">1</text><text x="214" y="138" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#2563eb" text-anchor="end">PREPARE</text><text x="56" y="184" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Check config</text><text x="56" y="208" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">Is encryption already</text><text x="56" y="228" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">configured?</text><rect x="270" y="100" width="190" height="150" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="302" cy="134" r="16" fill="#2563eb"/><text x="302" y="140" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">2</text><text x="444" y="138" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#2563eb" text-anchor="end">PREPARE</text><text x="286" y="184" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Generate a key</text><text x="286" y="208" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">32 random bytes,</text><text x="286" y="228" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">Base64-encoded</text><rect x="500" y="100" width="190" height="150" rx="14" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="532" cy="134" r="16" fill="#2563eb"/><text x="532" y="140" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">3</text><text x="674" y="138" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#2563eb" text-anchor="end">PREPARE</text><text x="516" y="184" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Write the config</text><text x="516" y="208" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">secretbox key, then</text><text x="516" y="228" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">identity fallback</text><rect x="730" y="100" width="190" height="150" rx="14" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="762" cy="134" r="16" fill="#d97706"/><text x="762" y="140" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">4</text><text x="904" y="138" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#d97706" text-anchor="end">APPLY</text><text x="746" y="184" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Wire up API server</text><text x="746" y="208" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">flag + volume mount;</text><text x="746" y="228" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">API server restarts</text><rect x="730" y="300" width="190" height="150" rx="14" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="762" cy="334" r="16" fill="#d97706"/><text x="762" y="340" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">5</text><text x="904" y="338" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#d97706" text-anchor="end">APPLY</text><text x="746" y="384" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Verify API server</text><text x="746" y="408" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">kube-apiserver Pod</text><text x="746" y="428" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">is Running</text><rect x="500" y="300" width="190" height="150" rx="14" fill="#f0fdf4" stroke="#86efac" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="532" cy="334" r="16" fill="#16a34a"/><text x="532" y="340" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">6</text><text x="674" y="338" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#16a34a" text-anchor="end">VERIFY</text><text x="516" y="384" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Test a new Secret</text><text x="516" y="408" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">etcd value starts</text><text x="516" y="428" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">with k8s:enc:</text><rect x="270" y="300" width="190" height="150" rx="14" fill="#f0fdf4" stroke="#86efac" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="302" cy="334" r="16" fill="#16a34a"/><text x="302" y="340" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">7</text><text x="444" y="338" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#16a34a" text-anchor="end">VERIFY</text><text x="286" y="384" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Re-encrypt old data</text><text x="286" y="408" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">rewrite every Secret</text><text x="286" y="428" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">with kubectl replace</text><rect x="40" y="300" width="190" height="150" rx="14" fill="#f0fdf4" stroke="#86efac" stroke-width="1.5" filter="url(#f7-sh)"/><circle cx="72" cy="334" r="16" fill="#16a34a"/><text x="72" y="340" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">8</text><text x="214" y="338" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="11" font-weight="700" fill="#16a34a" text-anchor="end">VERIFY</text><text x="56" y="384" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="15" font-weight="700" fill="#0f172a" text-anchor="start">Remove identity</text><text x="56" y="408" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">only after verifying</text><text x="56" y="428" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#475569" text-anchor="start">all data is encrypted</text><path d="M230 175 L270 175" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f7-a-slate)"/><path d="M460 175 L500 175" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f7-a-slate)"/><path d="M690 175 L730 175" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f7-a-slate)"/><path d="M825 250 L825 300" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f7-a-slate)"/><path d="M730 375 L690 375" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f7-a-slate)"/><path d="M500 375 L460 375" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f7-a-slate)"/><path d="M270 375 L230 375" fill="none" stroke="#64748b" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" marker-end="url(#f7-a-slate)"/><rect x="225.0" y="477.0" width="150" height="26" rx="13.0" fill="#eff6ff" stroke="#93c5fd"/><text x="300" y="494.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#2563eb" text-anchor="middle">Prepare</text><rect x="405.0" y="477.0" width="150" height="26" rx="13.0" fill="#fffbeb" stroke="#fcd34d"/><text x="480" y="494.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#d97706" text-anchor="middle">Apply</text><rect x="595.0" y="477.0" width="190" height="26" rx="13.0" fill="#f0fdf4" stroke="#86efac"/><text x="690" y="494.6" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="600" fill="#16a34a" text-anchor="middle">Verify and migrate</text><text x="480" y="525" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif" font-size="13" font-weight="400" fill="#64748b" text-anchor="middle">Do the apply steps on every control-plane node, one node at a time.</text><rect x="0.75" y="0.75" width="958.5" height="548.5" rx="16" fill="none" stroke="#cbd5e1" stroke-width="1.5"/><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo3OWUxNGNmMS1lOTkwLTRhNWMtYmJhNS0xODk3MDJkNGQxOGIAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaGvvVsX/Rm3kHexW7cf37h8AAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDo4YjJiY2Q1MS04NDA4LTRmMzEtYWYyZi0yY2I3NmU3ODFmMmJscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNodx6BpSOv1+ObfGTw6GtGMQAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggFRv3qZyAcrLrHndawH+sBJXbR8Udjf4zancF1h+KKeCkZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaE+arIKNHU2ecuMFANy9LZcAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRMAAAAAAAAAAAAAAAAZGhhc2hYIF5wF/9ob9Pr3IcPMEcY33+HUS/iPrSBO3BCRs9jPS6rZG5hbWVuanVtYmYgbWFuaWZlc3RqZXhjbHVzaW9uc4GiZXN0YXJ0GTfFZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjc5ZTE0Y2YxLWU5OTAtNGE1Yy1iYmE1LTE4OTcwMmQ0ZDE4Yi9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjU4OWVkODcxLTk0YTktNDBhZi04NGIzLTY1OWYxYWI5MzMwMXJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCAVG/epnIBysused1rAf6wEldtHxR2N/jNqdwXWH4op4KJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggeoOXAK2CZcRmLbyvc/rL5tKAyIh6EpEwPhdgkfGmmX2iY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFgglt7Sxf1Ot46CgujEo0MZvOYpAR6lkb7PvYoPhc79Q4d0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQDJFQXp7+qT78p97B4F3BkmI44L8lIGJmbsyj9pZIcG77VKSYA8DYpnDW8kjnsBLXGQzLfO5MK6Tfoqsi31pDWY=</c2pa:manifest></metadata></svg>

### Step 1: Check whether encryption is already configured

```bash
sudo grep encryption-provider-config /etc/kubernetes/manifests/kube-apiserver.yaml
```

- **No output:** encryption is not configured. Continue.
- **A path is shown:** encryption is already configured. Open that file and **extend** it; do not replace it. Check that the first provider is a real encryption provider and not `identity`.

### Step 2: Generate a key

```bash
head -c 32 /dev/urandom | base64
```

This prints a 32-byte random key, Base64-encoded. Copy it, and **store a backup in a secure place**. If you lose this key, every Secret encrypted with it becomes unreadable.

### Step 3: Create the EncryptionConfiguration

Create `encryption-config.yaml`:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - secretbox:
          keys:
            - name: key1
              secret: <BASE64_ENCODED_32_BYTE_KEY>
      - identity: {}
```

| Part | Meaning |
| :--- | :--- |
| `resources: secrets` | Encrypt Secret objects (you can add other resources, such as `configmaps`) |
| `providers` | Ordered list of ways to encrypt and decrypt |
| `secretbox` | A strong, modern provider for locally stored keys |
| `keys` | Named keys. The name is stored with each object so the right key is used to decrypt |
| `identity: {}` | "No encryption". Lets the API server still read Secrets written before encryption was enabled |

> **Why order matters:** the **first** provider encrypts every new write. **All** providers in the list are tried when reading. If `identity` were first, new data would be stored unencrypted.

> **Choosing a provider:** Kubernetes documentation currently recommends `secretbox` for locally managed keys and **KMS v2** for production (Section 10). `aescbc`, common in older tutorials, works but is not recommended because of CBC padding-oracle concerns. With any local-key provider, the key sits in a file on the control-plane disk, so protect it carefully.

### Step 4: Configure kube-apiserver

On a kubeadm cluster the API server runs as a **static Pod**, defined in `/etc/kubernetes/manifests/kube-apiserver.yaml`.

> **Warning:** Editing this file restarts the API server, and `kubectl` will be briefly unavailable. In production, schedule a maintenance window. In an HA cluster, change **one control-plane node at a time**, and put the **same** config file on every control-plane node.

**1. Place the file and lock down permissions:**

```bash
sudo mkdir -p /etc/kubernetes/enc
sudo mv encryption-config.yaml /etc/kubernetes/enc/
sudo chown root:root /etc/kubernetes/enc/encryption-config.yaml
sudo chmod 600 /etc/kubernetes/enc/encryption-config.yaml
```

**2. Back up the manifest outside the manifests directory** (files left in that directory are treated as Pods):

```bash
sudo cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak
```

**3. Edit `/etc/kubernetes/manifests/kube-apiserver.yaml`** and merge in these three changes.

Add this flag under the container's `command`:

```yaml
    - --encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml
```

Add this under the container's `volumeMounts`:

```yaml
    - name: encryption-config
      mountPath: /etc/kubernetes/enc
      readOnly: true
```

Add this under the Pod's `volumes`:

```yaml
  - name: encryption-config
    hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
```

> **Note:** Add to the existing lists. Do not replace the manifest's current `command`, `volumeMounts` or `volumes`.

### Step 5: Verify the API server is healthy

```bash
kubectl get pods -n kube-system
```

Wait until `kube-apiserver-<node>` is `Running`. If `kubectl` does not respond for more than a couple of minutes, check from the node:

```bash
sudo crictl ps -a | grep kube-apiserver
sudo crictl logs <container-id>
```

If it will not start, see [Troubleshooting](#15-troubleshooting).

### Step 6: Verify new Secrets are encrypted

Create a new Secret and inspect it in `etcd` using the command from Section 7:

```bash
kubectl create secret generic enc-test --from-literal=key1=supersecret
```

Read `/registry/secrets/default/enc-test` with `etcdctl ... | hexdump -C`. You should now see a prefix naming the provider and key, followed by unreadable bytes:

```text
k8s:enc:secretbox:v1:key1:...
```

Meanwhile, the API still returns the value normally:

```bash
kubectl get secret enc-test -o jsonpath='{.data.key1}' | base64 --decode
# supersecret
```

If you see `supersecret` in the `etcd` output, encryption is **not** active. Recheck Steps 3–5.

---

## 10. Going further: KMS v2 and external key management

With `secretbox`, the key lives in a file on the control plane. If an attacker can read that file *and* `etcd`, encryption does not help. A **KMS provider** keeps the master key outside the cluster (for example, in a cloud KMS or HSM).

The API server uses **envelope encryption**: it encrypts each Secret with a **DEK**, and the external KMS encrypts the DEK with a **KEK** that never leaves the KMS.

```mermaid
sequenceDiagram
    participant A as kube-apiserver
    participant P as KMS plugin
    participant K as External KMS
    participant E as etcd

    Note over A: Secret to store
    A->>A: Encrypt Secret with a DEK
    A->>P: Encrypt this DEK
    P->>K: Encrypt DEK with KEK
    K-->>P: Encrypted DEK
    P-->>A: Encrypted DEK
    A->>E: Store encrypted Secret + encrypted DEK
    Note over A,E: Reading reverses the flow: the KMS decrypts the DEK,<br/>and the API server decrypts the Secret
```

Key points:

- Use **KMS v2** (stable since Kubernetes 1.29). KMS v1 is deprecated.
- The KMS plugin runs next to the API server and talks to it over a local socket.
- On managed Kubernetes, this is what the provider's "envelope encryption" setting enables for you.
- Your cloud's KMS key becomes a critical dependency. If it is deleted or access is lost, your Secrets are unrecoverable.

Setup details differ by KMS and plugin. Follow the official guide linked in [Further reading](#18-further-reading).

---

## 11. Encrypting Secrets that already exist

**Enabling encryption at rest does not encrypt data already stored.** Kubernetes encrypts objects when it *writes* them. Existing Secrets stay as they were until they are rewritten.

Rewrite every Secret so the API server saves it again with the new provider:

```bash
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

Then verify a few old Secrets in `etcd` (Section 9, Step 6). They should now start with `k8s:enc:`.

> **For larger clusters:** run the migration in smaller batches (for example, namespace by namespace), watch API server load, and re-run if you see conflict errors from concurrent changes.

### Step 8 (final): remove the `identity` fallback

Once **all** Secrets are verified as encrypted, remove `- identity: {}` from `encryption-config.yaml` and restart the API server(s). From then on, any unencrypted Secret fails to read, which makes mistakes visible instead of silent.

> **Warning:** Do not remove `identity` (or old keys) before verifying the migration, and keep old etcd backups in mind. **Backups taken before encryption was enabled still contain plaintext Secrets.** Protect or delete them.

---

## 12. Rotating encryption keys

Rotate keys on a schedule, and immediately if a key may have leaked. (This section covers the encryption key. TLS certificates are renewed differently: see [Section 8.1](#81-certificates-for-etcd-and-the-api-server).) The safe order matters, especially in HA clusters:

1. **Add the new key as the second key** in the provider's `keys` list, on every control-plane node.
2. **Restart every API server**, so all of them can *decrypt* with the new key.
3. **Move the new key to the first position** and restart the API servers. New writes now use the new key.
4. **Re-encrypt everything**: `kubectl get secrets --all-namespaces -o json | kubectl replace -f -`
5. **Remove the old key** from the config and restart.

```yaml
keys:
  - name: key2          # new key: first, used for writing
    secret: <NEW_KEY>
  - name: key1          # old key: kept only until re-encryption finishes
    secret: <OLD_KEY>
```

---

## 13. Best practices

| # | Practice | Why |
| :-: | :--- | :--- |
| 1 | **Enable encryption at rest** (KMS v2 where possible) | Protects `etcd` and its backups |
| 2 | **Apply least-privilege RBAC** | Limit `get`, `list` and `watch` on Secrets; use `resourceNames` |
| 3 | **Never commit Secrets to Git** | Base64 is not protection. Use Sealed Secrets, SOPS or an external secret manager |
| 4 | **Protect and back up encryption keys** | A lost key means lost data; a leaked key means exposed data |
| 5 | **Use an external secret manager for production** | HashiCorp Vault, cloud secret managers, External Secrets Operator or the Secrets Store CSI Driver centralize rotation and auditing |
| 6 | **Prefer volumes to environment variables for sensitive data** | Env vars leak into logs, crash dumps and debug output |
| 7 | **Restrict `etcd` access** | Only the API server and administrators should reach it |
| 8 | **Enable audit logging** | Know who read which Secret and when |
| 9 | **Rotate credentials regularly** | Limits the impact of any leak |
| 10 | **Mark stable Secrets `immutable: true`** | Prevents accidental edits and reduces API server load |
| 11 | **Track and renew TLS certificates** | `kubeadm certs check-expiration`; expired etcd or API server certificates cause outages |
| 12 | **Keep keys and backups apart** | A backup stored next to its decryption key protects nothing |

### Which control stops which threat?

| Threat | Control |
| :--- | :--- |
| Credentials found in the source repository | Keep Secrets out of Git; use a secret manager |
| A user or Pod reads Secrets it should not | RBAC, separate namespaces, restricted Pod creation |
| Someone reads `etcd` or an `etcd` backup | Encryption at rest, restricted `etcd` access, protected backups |
| Someone steals the encryption key file | KMS v2 (key stays outside the cluster) |
| A secret leaks through logs or crash dumps | Mounted files instead of env vars; log scrubbing |
| A leaked credential stays valid forever | Rotation; short-lived credentials from a secret manager |
| Someone connects to etcd or the API server with a stolen client certificate | Protect CA and client keys, restrict etcd network access, short certificate lifetimes, rotate the CA if its key leaks |
| Certificates expire and the cluster or an app goes down | `kubeadm certs check-expiration`, cert-manager for application certificates, expiry alerts |

---

## 14. Common mistakes

| Mistake | Do this instead |
| :--- | :--- |
| Thinking Base64 means encrypted | Treat Base64 as plain text; add RBAC and encryption at rest |
| Storing passwords in ConfigMaps | Use Secrets for anything sensitive |
| Committing Secret YAML to Git | Use Sealed Secrets, SOPS or an external secret manager |
| Assuming old Secrets are encrypted after enabling encryption | Rewrite them (Section 11) and verify in `etcd` |
| Putting `identity` first in the provider list | Put a real provider first; `identity` last, then remove it after migration |
| Giving broad Secret access (`list` on all Secrets) | Use least-privilege Roles with `resourceNames` |
| Losing the encryption key | Back it up securely; document recovery and rotation |
| Using `echo` without `-n` when encoding | Use `echo -n`, or use `stringData` |
| Forgetting that env vars do not update | Restart Pods after changing a Secret, or use a volume |
| Assuming encryption solves everything | Combine encryption, RBAC, auditing and good habits |
| Confusing TLS certificates with the encryption key | They are separate: TLS secures connections, the key secures stored data ([Section 8](#8-certificates-and-keys-who-needs-what)) |
| Using the cluster CA (`ca.crt`) with `etcdctl` | etcd has its own CA: use `etcd/ca.crt` |
| Letting kubeadm certificates expire | Monitor with `kubeadm certs check-expiration` and renew early |
| Storing the encryption key with the etcd backups | Keep them in different places with different access |
| Baking application private keys into images or Git | Use `kubernetes.io/tls` Secrets, cert-manager or a secret manager |

---

## 15. Troubleshooting

| Symptom | Likely cause and fix |
| :--- | :--- |
| `kubectl` stops responding after editing the API server manifest | Syntax error, wrong path or missing mount. Check `crictl logs`; restore `/root/kube-apiserver.yaml.bak` |
| API server log: cannot read the encryption config file | The `volumeMounts` and `volumes` entries are missing or the path is wrong |
| `etcd` still shows plaintext for a **new** Secret | The flag was not applied, or `identity` is first in the list |
| `etcd` still shows plaintext for an **old** Secret | Not rewritten yet. Run the Section 11 command |
| Errors like "unable to decrypt" or Secrets unreadable | The key used to write the data is missing from the config. Re-add it |
| Pod cannot start: `secret "app-secret" not found` | Wrong namespace or name. Check with `kubectl get secrets -n <namespace>` |
| Pod cannot start: `couldn't find key X in Secret` | The `key:` in `secretKeyRef` does not match a key in the Secret |
| Env var still shows the old value after updating the Secret | Environment variables are read once at start. Restart the Pod |
| Decoded value has an extra newline | The value was encoded with `echo` instead of `echo -n` |
| `etcdctl`: `x509: certificate signed by unknown authority` | Wrong `--cacert`. Use the **etcd** CA (`/etc/kubernetes/pki/etcd/ca.crt`), not the cluster CA |
| `tls: bad certificate` or `certificate has expired` | Run `kubeadm certs check-expiration`, renew with `kubeadm certs renew all`, restart control-plane Pods |
| Application still serves an old certificate after renewal | The app has not reloaded the mounted file. Reload or restart the Pod |
| cert-manager Certificate never becomes Ready | `kubectl describe certificate NAME` and check the issuer and challenge events |

---

## 16. Cleanup

Remove the test objects created in this guide:

```bash
kubectl delete secret app-secret my-secret enc-test
kubectl delete pod webapp-envfrom webapp-single webapp-volume
rm db.env
```

---

## 17. Command cheat sheet

| Task | Command |
| :--- | :--- |
| Create from literals | `kubectl create secret generic NAME --from-literal=KEY=VALUE` |
| Create from an env file | `kubectl create secret generic NAME --from-env-file=FILE` |
| Create from a file | `kubectl create secret generic NAME --from-file=FILE` |
| Create from YAML | `kubectl apply -f secret.yaml` |
| List Secrets | `kubectl get secrets` |
| Describe a Secret | `kubectl describe secret NAME` |
| View as YAML | `kubectl get secret NAME -o yaml` |
| Decode one value | `kubectl get secret NAME -o jsonpath='{.data.KEY}' \| base64 --decode` |
| List in all namespaces | `kubectl get secrets --all-namespaces` |
| Check permissions | `kubectl auth can-i get secret/NAME --as=USER` |
| Re-encrypt all Secrets | `kubectl get secrets --all-namespaces -o json \| kubectl replace -f -` |
| Generate a 32-byte key | `head -c 32 /dev/urandom \| base64` |
| Check control-plane certificate expiry | `sudo kubeadm certs check-expiration` |
| Renew control-plane certificates | `sudo kubeadm certs renew all` |
| Inspect a certificate | `openssl x509 -in FILE -noout -subject -issuer -dates` |
| Create a TLS Secret | `kubectl create secret tls NAME --cert=tls.crt --key=tls.key` |
| Snapshot etcd | `etcdctl snapshot save FILE` (with endpoint and certificate flags) |

---

## 18. Further reading

- [Kubernetes Secrets (concepts)](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Good practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Encrypting confidential data at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [Using a KMS provider for data encryption](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/)
- [PKI certificates and requirements](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [etcd security model](https://etcd.io/docs/latest/op-guide/security/)
- [cert-manager documentation](https://cert-manager.io/docs/)

> Provider options and Kubernetes versions change. Check the official documentation for your cluster version before applying changes in production.

---

## Conclusion

Secrets separate sensitive configuration from your code, but creating one is only the first step. Remember the key ideas:

1. **Base64 is encoding, not encryption.**
2. **RBAC decides who can read Secrets** through the API.
3. **Encryption at rest protects `etcd`**, but only for data written after you enable it. Re-write existing Secrets.
4. **Keys are the new secret.** Protect, back up and rotate them, and prefer KMS v2 or a managed secret store for production.
5. **Know your certificates and keys.** TLS certificates secure connections, the encryption key secures stored data, application certificates secure your workloads. Keep each one protected, monitored and stored away from the data it guards.

Layer these controls, and your credentials stay protected even when one layer fails.
