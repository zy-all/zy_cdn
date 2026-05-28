# ZyCDN - Enterprise Self-Built CDN System

<p align="center">
  <strong>🚀 Out-of-the-box Private CDN Solution</strong>
</p>

<p align="center">
  <a href="https://zycdn.com">Website</a> •
  <a href="https://zycdn.com/zh/docs">Docs</a> •
  <a href="https://zycdn.com/zh/features">Features</a> •
  <a href="https://zycdn.com/zh/pricing">Pricing</a>
</p>

---

## ✨ Features

- 🔒 **Private Deployment** - Data stays on your own servers, compliance-ready
- 🛡️ **WAF Firewall** - SQL injection, XSS, CC attack protection
- ⚡ **DDoS Protection** - Layer 4/7 traffic scrubbing
- 📦 **Multi-level Cache** - Memory + disk cache, 90%+ hit rate
- 🔐 **SSL Management** - Auto certificate issuance and renewal
- 🌐 **Smart Routing** - Geo-based + load-aware node selection
- 📊 **Visual Dashboard** - Domain, node, and log management
- 🚀 **One-click Deploy** - Node installation and batch operations

---

## 🚀 Quick Start

### Requirements

- OS: CentOS 7+ / Ubuntu 18.04+ / Debian 9+
- Specs: 4 cores, 8GB RAM minimum
- Network: Public IP, ports 80/443 open

### Install Control Panel

```bash
# One-click install
curl -sSL https://zycdn.com/install.sh | bash

# Access dashboard at http://your-server-ip:8080
# Default credentials: admin / admin123
```

### Add Edge Node

```bash
# Run on edge server
curl -sSL https://zycdn.com/install.sh | bash -s -- --join YOUR_TOKEN
```

---

## 📖 Core Modules

### Domain Management
- Add acceleration domains
- Configure origin servers and fallback strategies
- Auto SSL certificate provisioning
- Cache rule configuration

### Security Protection
- WAF (SQL injection, XSS, command injection)
- CC protection (rate limiting, CAPTCHA)
- DDoS mitigation (L4/L7 scrubbing)
- Bot management (search engine vs. malicious crawlers)
- IP black/whitelist

### Cache Management
- Multi-level cache (memory + disk)
- Rule engine (path, extension, header-based)
- Cache prefetch and purge
- Hit rate analytics

### Node Operations
- One-click edge node installation
- Real-time config distribution
- Health monitoring and alerting
- Batch upgrades and version management

### Log Analytics
- Real-time access log search
- Attack log and security event analysis
- Traffic, bandwidth, request metrics
- CSV/JSON export

---

## 💰 Pricing

| Plan | Price | Nodes | Features |
|------|-------|-------|----------|
| Basic | $139/mo | 5 | Core CDN |
| Pro | $419/mo | 20 | WAF + DDoS |
| Enterprise | $979/mo | Unlimited | All features + priority support |

Details: [Pricing](https://zycdn.com/zh/pricing)

---

## 📚 Documentation

- [Quick Start](https://zycdn.com/zh/docs/quick-start)
- [Domain Configuration](https://zycdn.com/zh/docs/domain)
- [Security Settings](https://zycdn.com/zh/docs/security)
- [Node Management](https://zycdn.com/zh/docs/node)
- [Log Analytics](https://zycdn.com/zh/docs/logs)
- [API Reference](https://zycdn.com/zh/docs/api)

---

## 🤝 Support

- 📧 Email: support@zycdn.com
- 💬 WeChat: zycdn_support

---

## 📄 License

ZyCDN is commercial software. See [License](https://zycdn.com/zh/license).

---

## 🔗 Links

- [Website](https://zycdn.com)
- [Features](https://zycdn.com/zh/features)
- [Pricing](https://zycdn.com/zh/pricing)
- [Documentation](https://zycdn.com/zh/docs)
- [Changelog](https://zycdn.com/zh/changelog)
