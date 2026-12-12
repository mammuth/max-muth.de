+++
date = '2026-12-12'
draft = false
title = 'Stop Leaking Your Self-Hosted Services via Certificate Names and DNS'
description = "Certificate Transparency logs and DNS records can reveal every service in your homelab. Leverage wildcard certificates and wildcard DNS to keep those names private."
author = 'Max Muth'
tags = ['self-hosting', 'security']
+++

Storing sensitive data in a public, globally-distributed database that keeps all changes to it until infinity and is operated by third parties sounds scary to you and like something you'd never do?

Well, let's see whether you did it without realizing!

I'm generally a fan of using reverse proxies in combination with client certificates (mTLS) for securely exposing self-hosted services to the internet. It's a well functioning and frictionless alternative to using VPNs.

A common pattern is obviously to have separate subdomains per service, so for example `immich.yourdomain.org` and `nextcloud.yourdomain.org`.

That brings two risks though:

(a) **Privacy**: everyone will see which services you run. Saved _forever_ even if you stopped running it. Including timestamps when it was first created and shut down.

(b) **Security**: "You can't attack what you don't know exists." For services that are public (eg no VPN, mTLS etc), it allows attackers to discover which applications you're running on your server.

So why does knowing a hostname matter for security in the first place? Usually, reverse proxies are deployed on servers that handle requests for multiple hostnames. They do so via _virtual hosts_ and route traffic to upstream servers based on the provided hostname header in an HTTP request. If an attacker doesn't provide an existing hostname, most proxies will reject the request right here.

Note: Obfuscating which services you run is no _access control_. Always layer the techniques outlined in this post with additional measures for access control and security!

### How TLS certificates leak your service names
[Certificate Transparency](https://en.wikipedia.org/wiki/Certificate_Transparency) is a standard to enhance internet security by keeping a public log of every certificate, a certificate authority issues.

These logs are public and TLS certificates contain the hostnames it's valid for in the Common Name and SAN (Subject Alternative Name) fields.

Nerd fact: These Certificate Transparency logs are [Merkle Trees](https://en.wikipedia.org/wiki/Merkle_tree) which means that when someone tampers with it, it can be proofed. There are different auditors who check the public logs to ensure nothing was modified.

Let's check a real-world example! 

Using one public CT monitor that also features a web UI, we can check all the certificates that are issued for hostnames matching `*.google.com`: [https://crt.sh/?q=%.google.com](https://crt.sh/?q=%.google.com).
Since crt.sh times out a lot, here's a snapshot using certspotter.com instead:

```bash
$ curl -s "https://api.certspotter.com/v1/issuances?domain=google.com&include_subdomains=true&expand=dns_names"   | jq -r '.[].dns_names[]' | sort -u | wc -l
971
```

Whoa, a whopping 971 hostnames (many of which are even wildcards)! 

Let's look at some of them just out of curiosity:

```bash
$ curl -s "https://api.certspotter.com/v1/issuances?domain=google.com&include_subdomains=true&expand=dns_names"   | jq -r '.[].dns_names[]' | sort -u | shuf -n 15
lti.gemini.google.com
*.fuchsia.dev
account.google.com
channel-app.google
cbf-wsus.corp.google.com
zukunftswerkstatt.de
registry-sandbox.google
virtualappdelivery.io
debug.com
stxmosquitoproject.org
*.google.dev
*.asia-east1.gateway.dev
learn.mapsplatform.google.com
docs.actifio.com
*.source.bazel.build
```

#### How to mitigate
Luckily, it's fairly easy to mitigate - just stop requesting separate certificates for each subdomain and don't bundle them into one multi-SAN cert either. 

Or in other words, **create a wildcard certificate like `*.homelab.yourdomain.org`**. When using Let's Encrypt, you'll need a challenge provider that supports verifying wildcards, eg DNS challenge.

Privacy Warning: you'd still expose your home's IP address via DNS obviously. If you want to avoid this, don't use reverse proxies exposed to the internet and rather use tunneling solutions like Wireguard, [Headscale](https://github.com/juanfont/headscale) (open-source Tailscale implementation).

When using Caddy, you'd do something like this:

```caddyfile
*.homelab.yourdomain.org {
	tls {
		dns cloudflare {env.CF_API_TOKEN}
		resolvers 1.1.1.1 1.0.0.1
	}
	respond 404
}

nextcloud.homelab.yourdomain.org {
  ...
}
```

The only name (SAN) on the certificate that Caddy will create is `*.homelab.yourdomain.org`.

Note that this behavior also only got introduced as default recently in Caddy 2.10:

> As of Caddy 2.10, when automating a wildcard certificate, Caddy will use the wildcard certificate for individual subdomains in the configuration. It will not get certificates for individual subdomains unless explicitly configured to do so (e.g. with force_automate).
[- caddyserver.com](https://caddyserver.com/docs/automatic-https#wildcard-certificates)


### How DNS records leak your service names
An interesting fact about DNS is that there's no way to "get all records of a DNS zone". So at the first glimpse, this should prevent attackers from understanding which subdomain DNS records exist for a given zone, right?

When you create explicit DNS records for each service like `nextcloud.yourdomain.org A 42.42.42.42`, attackers who try discovering which services exist on a certain hostname, can easily just brute force a wordlist, given how cheap it is to perform DNS requests. 

#### Mitigation

Avoid service-specific DNS records and instead leverage wildcard DNS records. A DNS request for `nextcloud.yourdomain.org` would resolve to the wildcard record - just like every other hostname on their list. It won't leak to the attacker which of the attempted host names exist and which don't.

There is also a fun way to leak all your subdomains when using DNSSEC, referred to as [NSEC walking](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions#:~:text=Preventing%20domain%20walking). Most hosted DNS providers like Cloudflare, deSEC, Hetzner etc. are blocking it so I won't cover it here.
