+++
date = '2025-07-09'
title = 'Android Private DNS With Adguard Home'
description = 'Keep ad blocking and encrypted DNS on your Android phone away from home by pointing Private DNS at your own AdGuard Home instance.'
author = 'Max Muth'
tags = ['self-hosting', 'security', 'android']
+++

Personally, I see two main reasons why someone would want to run their own AdGuard DNS server:

- Block ads & trackers on any devices (eg TVs) in your home network
- Encrypt your DNS queries (it's 2025 after all)

But here's the thing: ideally, you also benefit from both of these advantages when being on the go with your phone. This is especially true because you might spend more time in networks you don't trust that much (but don't want to bother with running an always-on-VPN).

Luckily, Android makes this easy with their "private DNS" setting — something you still can't do out-of-the-box on macOS... (Windows 11 brought support for DoH)

### Prerequisites

- You have AdGuard Home running
- You have a domain pointing to its IP (either via a static IP or DynDNS)

### Introduction

Android's Private DNS feature doesn't use DNS over HTTPS (DoH) but DNS over TLS (DoT). Luckily, AdGuard supports both of them out of the box!
But there is one caveat: Some networks might block port 853 that is used for DoT, and you'll see the dreaded "Cannot connect to private DNS" error notification.

The main building blocks for configuring Android Private DNS to connect to the AdGuard Home instance in your homelab are as follows

- Get a TLS certificate (and make sure it renews)
- Enable DNS over TLS in AdGuard
- Configure your router & phone

### Get a TLS certificate

As the name _DNS over TLS_ implies, we require a TLS certificate. The following guide is an extension of AdGuard's own [documentation](https://github.com/AdguardTeam/AdguardHome/wiki/Encryption).

We'll get and renew certificates on the same host as AdGuard is running, because it needs to have access to them to terminate the DNS requests.
You can use any ACME-compatible client, this uses [lego](https://github.com/go-acme/lego) as an example and a [little helper script](https://github.com/ameshkov/legoagh) for downloading and running it.

```bash
mkdir -p /opt/tls && cd /opt/tls
curl -s https://raw.githubusercontent.com/ameshkov/legoagh/master/lego.sh --output lego.sh
chmod +x lego.sh
```

Ideally, we use the DNS challenge, so adapt the following environment variables to your DNS provider ([docs](https://github.com/go-acme/lego?tab=readme-ov-file#dns-providers)):

```bash
touch renew.sh && chmod +x renew.sh && vim renew.sh
```

And configure lego:

```bash
DOMAIN_NAME="example.org" EMAIL="you@email" DNS_PROVIDER="cloudflare" CLOUDFLARE_DNS_API_TOKEN="yourapitoken" ./lego.sh
```

Run it and note the path to the cert and key files.

Since this Let's Encrypt certificate will expire after 3 months, we want to ensure to renew it beforehand. Hence, add the renew script to your crontab:

```bash
crontab -e
# enter
0 8 1 * * /opt/tls/renew.sh # renew on first day of month
```

### Enable DNS over TLS in AdGuard

In your AdGuard web UI, go to Settings > Encryption settings and check "Enable Encryption".

Scroll down and provide the path to the TLS certificate and key.

### Configure your router

As mentioned, DNS over TLS uses port 853 (instead of port 53 like the plaintext DNS), so you'll want to forward that port from your router to your AdGuard host.

### Hardening – Only Allow Your Own Clients

Theoretically, you can already start using your AdGuard server via DNS over TLS (DoT). However, since it’s a public instance, any client can connect to it. In fact, you’ll notice this happening quickly if you check your logs.

To prevent unwanted use, you should whitelist the clients that are allowed to access your DNS server.

We want to allow two types of clients:
- All clients inside our local network
- Our Android phones

Fortunately, AdGuard makes it possible to whitelist both. For any DoT clients (like Android’s Private DNS), AdGuard treats any subdomain before your main DNS hostname as the [Client ID](https://github.com/AdguardTeam/AdGuardHome/wiki/Clients#clientid).

For example, if your DNS hostname is `dns.example.org`, you can configure Android Private DNS to connect to `phone-max-0f39b535.dns.example.org`. Requests from that phone will automatically be grouped under the client ID `phone-max-0f39b535`, which you can then whitelist.

It’s up to you whether you assign unique identifiers per device or reuse them. In either case, I recommend choosing identifiers that aren’t easily guessable or brute-forceable.

Now go to `AdGuard Settings > DNS > Access settings` and enter the client IDs you’ve defined. For your local network, whitelist its CIDR range, e.g., `192.168.0.0/16` (or whatever matches your network topology).

Things to keep in mind:
- Your TLS certificate must be a wildcard certificate for `*.dns.example.org`.
- Your DNS records must resolve all subdomains to your AdGuard Home server’s IP.

### Hardening – VM

Since you now exposed your AdGuard instance _publicly on the internet_, make sure to follow some basic hardening best practices.

- don't run AdGuard on the same host as other important services
- don't run AdGuard as a privileged LXC (UID 0 inside = UID 0 on host)
- keep it updated
- harden your network, e.g. put AdGuard into a VLAN or setup firewall rules that restrict the communication to other hosts in the network
- don't mount any network shares into the container

This list is not exhaustive — consider it a starting point for your own research.
