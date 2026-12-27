# Free hosting with GitHub and Cloudflare Pages

**₹0 setup** — Push your website to GitHub. Cloudflare Pages deploys it automatically and provides HTTPS and a free `pages.dev` subdomain. A custom domain is optional and usually costs money to register and renew.

## 1. Publish your website

1. In your GitHub repository, create `public/index.html` with `<h1>My website is live</h1>` and commit it.
2. Open the [Cloudflare dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create application** → **Pages**.
3. Choose Git import, connect GitHub and select your repository.
4. Use these settings for the sample website.

| Setting | Value |
|---|---|
| Production branch | Your default branch, usually `main` |
| Framework | None |
| Build command | `exit 0` |
| Output directory | `public` |
| Root directory | Leave blank |

5. Select **Save and Deploy**. Open the assigned URL and check for **My website is live**.

**You can stop here.** Each push to the production branch updates your site.

## 2. Connect a custom domain (optional)

Replace `example.com` with your domain and `my-project.pages.dev` with your assigned hostname.

### Subdomain — www.example.com

1. In your Pages project, open **Custom domains** → **Set up a custom domain**. Add `www.example.com` first to avoid error 522.
2. If Cloudflare manages DNS, confirm the suggested record. Otherwise, add the record below at your DNS provider. In Route 53, open **Hosted zones** → **example.com** → **Create record**.

| Type | Name | Target | TTL |
|---|---|---|---|
| CNAME | `www` | `my-project.pages.dev` | 300 seconds or Auto |

Use the hostname without `https://`. If `www` already serves a site, save its records before replacing them. Leave the root domain unchanged.

### Root domain — example.com

1. Add the domain to the same Cloudflare account as your Pages project.
2. If moving DNS, verify all existing records, including email. Follow the [DNSSEC and nameserver steps](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/) at your registrar. Wait for the zone to become **Active**.
3. In **Custom domains**, add `example.com` and confirm the automatic CNAME. Cloudflare handles CNAME flattening at the root.
4. Add `www.example.com` separately if you want both addresses.

## 3. DNS record types

For this setup, use the Pages **CNAME**. The other rows are examples only. `@` means the root domain.

| Record | Purpose | Example name | Example value |
|---|---|---|---|
| A | Maps a hostname to IPv4 | `app` | `192.0.2.10` |
| AAAA | Maps a hostname to IPv6 | `app` | `2001:db8::10` |
| CNAME | Points one hostname to another | `www` | `my-project.pages.dev` |
| NS | Delegates a zone to authoritative nameservers | `@` | `ns1.example.net.` |
| MX | Routes incoming email by priority | `@` | `10 mail.example.com.` |
| TXT | Publishes verification or email policy text | `@` | `site-verification=sample` |
| CAA | Controls which certificate authorities may issue certificates | `@` | `0 issue "letsencrypt.org"` |
| SRV | Advertises a service host and port | `_sip._tcp` | `10 5 5060 sip.example.com.` |
| PTR | Maps an IP address back to a hostname in reverse DNS | `10.2.0.192.in-addr.arpa.` | `app.example.com.` |
| SOA | Stores zone administration and timing information | `@` | Managed by the DNS provider |

## 4. Verify DNS and HTTPS

Wait for **Active** in Pages. Replace the examples with your own domain and run on macOS or Linux.

```bash
dig +short NS example.com
dig +short CNAME www.example.com
dig +short A www.example.com
curl -I https://www.example.com
```

| Result | What to check |
|---|---|
| HTTP 200 or expected redirect | Open the final URL and verify the page |
| No visible CNAME | Proxied or flattened records may return IP addresses instead |
| 404 | Check for `index.html` in the output directory |
| 522 | Confirm the hostname was added in Pages |
| HTTPS pending | Check DNS and restrictive CAA records |

[Git deployment guide](https://developers.cloudflare.com/pages/get-started/git-integration/) · [Custom domain guide](https://developers.cloudflare.com/pages/configuration/custom-domains/) · [DNS record reference](https://developers.cloudflare.com/dns/manage-dns-records/reference/dns-record-types/)

<details>
<summary>Compare free hosting options</summary>

| Rank | Platform | Free subdomain example | Best for |
|---|---|---|---|
| 🥇 1 | [Cloudflare Pages](https://pages.cloudflare.com/) | `atul.pages.dev` | Professional websites |
| 🥈 2 | [GitHub Pages](https://pages.github.com/) | `atulkamble.github.io` | Portfolio and documentation |
| 🥉 3 | [Vercel](https://vercel.com/) | `atul.vercel.app` | React and Next.js |
| 4 | [Netlify](https://www.netlify.com/) | `atul.netlify.app` | Frontend applications |
| 5 | [Firebase Hosting](https://firebase.google.com/products/hosting) | `atul.web.app` | Web applications |

</details>
