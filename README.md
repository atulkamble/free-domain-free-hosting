# Free Domain + Free Hosting

## Top websites for free hosting

| Rank | Platform | Free subdomain example | Best for |
|---|---|---|---|
| 🥇 1 | [Cloudflare Pages](https://pages.cloudflare.com/) | `atul.pages.dev` | Professional websites |
| 🥈 2 | [GitHub Pages](https://pages.github.com/) | `atulkamble.github.io` | Portfolio and documentation |
| 🥉 3 | [Vercel](https://vercel.com/) | `atul.vercel.app` | React and Next.js |
| 4 | [Netlify](https://www.netlify.com/) | `atul.netlify.app` | Frontend applications |
| 5 | [Firebase Hosting](https://firebase.google.com/products/hosting) | `atul.web.app` | Web applications |

## 🏆 Best recommendation — Cloudflare Pages

- Free hosting
- Free `pages.dev` subdomain
- Free SSL/HTTPS
- Global CDN
- GitHub integration
- Automatic deployment
- 500 builds per month on the free plan
- Custom domain support

Cloudflare supports automatic deployments from GitHub with preview environments. [Cloudflare Pages docs](https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/?utm_source=chatgpt.com)

## Best practice architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Automatic Build and Deployment]
    C --> D[Cloudflare Pages]
    D --> E[Global CDN and HTTPS]
    E --> F[Website Visitors]
```

## Recommended setup

| Component | Technology | Monthly cost |
|---|---|---:|
| Source code | GitHub | ₹0 |
| Hosting | Cloudflare Pages | ₹0 |
| Subdomain | pages.dev | ₹0 |
| SSL certificate | Cloudflare | ₹0 |
| CDN | Cloudflare | ₹0 |
| CI/CD | Git integration | ₹0 |
| **Total** | | **₹0** |

## Connect GitHub, hosting and DNS

### 1. Deploy a static website

1. Choose a GitHub repository containing your website. For a simple lab, create `public/index.html` in your repository and commit the following HTML.

   ```html
   <!doctype html>
   <html lang="en">
     <meta charset="utf-8">
     <title>Hosting lab</title>
     <h1>Cloudflare Pages is live</h1>
   </html>
   ```

2. Open the [Cloudflare dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create application**. Choose **Pages** and the Git import option.
3. Connect GitHub, grant access to the website repository and select it.
4. Use these settings for the sample above.

   | Setting | Value |
   |---|---|
   | Production branch | Your default branch, usually `main` |
   | Framework preset | None |
   | Build command | `exit 0` |
   | Build output directory | `public` |
   | Root directory | Leave blank |

5. Select **Save and Deploy**. Open the assigned HTTPS URL and check for **Cloudflare Pages is live**. Copy the actual hostname for the next step.
6. Change the heading and push to the production branch. Confirm that Pages deploys the new version automatically.

**For a ₹0 lab, stop here.** Cloudflare manages the DNS and certificate for the assigned `pages.dev` address.

### 2. Connect a domain you own

Replace `example.com` and `my-project.pages.dev` with your domain and assigned Pages hostname. Choose the route that matches your DNS setup.

| Desired address | DNS provider | Action |
|---|---|---|
| `www.example.com` or `lab.example.com` | Route 53 or another external provider | Follow option A |
| `example.com` | Cloudflare | Follow option B |
| `www.example.com` | Cloudflare | Follow option B from step 3 if the zone is active |

#### Option A — Keep existing DNS and connect a subdomain

1. In **Workers & Pages**, open the project → **Custom domains** → **Set up a custom domain**. Enter `www.example.com` and continue **before** creating the DNS record. Skipping this association can cause error 522.
2. At your current DNS provider, open the authoritative public zone for `example.com`. In Route 53, use **Hosted zones** → **example.com** → **Create record**.
3. Check whether `www` already serves another site. Save its current values before replacing conflicting records. A CNAME cannot coexist with A or AAAA records at the same name.
4. Create this record. Use only the hostname as the target, without `https://` or a path.

   | Type | Name | Target | TTL |
   |---|---|---|---|
   | CNAME | `www` | `my-project.pages.dev` | 300 seconds or Auto |

5. Return to Pages and complete validation. The root domain remains unchanged.

#### Option B — Connect the root domain through Cloudflare DNS

1. Add `example.com` to the same Cloudflare account as the Pages project. Compare the imported records with your existing zone, including email, verification and application records.
2. If migrating DNS, follow [Cloudflare’s nameserver instructions](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/), including the DNSSEC steps if enabled. Update the nameservers at your registrar and wait for the zone to become **Active**.
3. Open **Workers & Pages** → your project → **Custom domains** → **Set up a custom domain**. Enter `example.com`.
4. Review any existing website records and confirm the proposed DNS change. Cloudflare creates the Pages CNAME and uses CNAME flattening at the root.
5. Repeat the custom domain setup for `www.example.com` if you want both addresses. To send visitors to one preferred address, configure a redirect separately.

### 3. Understand DNS record types

`@` represents the zone root in many DNS editors. The examples below illustrate record formats. **Do not add every row.** Pages normally needs only the CNAME described above.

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

### 4. Verify DNS and HTTPS

Wait for the custom domain to show **Active** in Pages. Replace the example names before running these commands on macOS or Linux.

```bash
dig +short NS example.com
dig +short CNAME www.example.com
dig +short A www.example.com
curl -I https://www.example.com
```

- For external DNS, expect the CNAME to match your Pages hostname. Proxied or flattened records may return IP addresses instead.
- Expect HTTP 200 or an intentional redirect. Open the final URL and verify the heading and HTTPS certificate.
- If the site returns 404, check that the deployed output directory contains `index.html`. If certificate validation stalls, check for restrictive CAA records before changing DNS.

[Git deployment guide](https://developers.cloudflare.com/pages/get-started/git-integration/) · [Custom domain guide](https://developers.cloudflare.com/pages/configuration/custom-domains/) · [DNS record reference](https://developers.cloudflare.com/dns/manage-dns-records/reference/dns-record-types/)

## Professional domain options

| Domain example | Cost |
|---|---|
| `cloudnautic.pages.dev` | Free |
| `cloudnautic.github.io` | Free |
| `cloudnautic.vercel.app` | Free |
| `cloudnautic.com` | Paid annually |
| `cloudnautic.in` | Paid annually |

Domain examples are subject to availability. Free provider addresses are subdomains. Independently registered domains generally require renewal payments. [Domain Extension Prices](https://pricing.registrar.cloudflare.com/?q=com\&utm_source=chatgpt.com)

**My recommendation for you**

- **Personal portfolio:** GitHub Pages
- **Cloud and DevOps training website:** Cloudflare Pages
- **Student practice projects:** GitHub Pages
- **Professional business website:** Existing custom domain + Cloudflare Pages

**Best overall combination — GitHub + Cloudflare Pages + Free HTTPS + Free Subdomain.**
