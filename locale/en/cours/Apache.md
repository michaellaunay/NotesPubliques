---
schema_version: 1
uid: 01M02EX5ASHF5BX2TB539S9VE9
titre: Apache HTTP Server
aliases:
- Apache
- httpd
- Apache2
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- web
- apache
- http
- tls
- reverse-proxy
resume: 'Practical course on Apache HTTP Server 2.4: architecture, Debian/Ubuntu installation, VirtualHost, authorization, TLS/ACME, HTTP/2, PHP-FPM, reverse proxy, logging, performance, security, and troubleshooting.'
niveau: intermediaire
prerequis:
- '[[GNULinux]]'
- '[[Initialisation système et des services]]'
- '[[Sécurité avancée sous Linux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-02
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5ASSYXAGZVA14CDPYP3
empreinte_source: a97ed6e188c9b23ca5c6b388697383a6
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 16 — Le protocole HTTP et le serveur Apache|16]].

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 330 to 15,055 words, complete replacement of previous text) verified on the same day: diagram, titles, links, and dated statements checked. The previous version remains in the git history of the repository.

# Apache HTTP Server

> [!abstract] Objective
> Understand Apache HTTP Server well enough to **design, deploy, secure, and troubleshoot** a modern web server. The goal is not to memorize a collection of directives, but to know where each configuration applies, how to verify its effect, and how to avoid historical errors still prevalent in older tutorials.

See also: [[GNULinux]], [[Initialisation système et des services]], [[Sécurité avancée sous Linux]], [[Docker]], [[Postfix]].

> [!important] Status as of August 2026
> The upstream stable branch is **Apache HTTP Server 2.4**. The recommended upstream version as of August 31, 2026, is **2.4.68**, released on June 8, 2026. On Debian or Ubuntu, it's normal to install the package maintained by the distribution rather than compiling the latest upstream version: distributions may backport security fixes without changing the version number in the same way as upstream.

# 1. Apache, Apache HTTP Server, and `httpd`

The official project name is **Apache HTTP Server**. Its executable has historically been named `httpd` on many distributions.

On Debian and Ubuntu, the package and service primarily use the name:

```text
apache2
```

Thus, you'll encounter the following expressions:

```text
Apache HTTP Server   nom du logiciel
httpd                nom générique/historique du démon
apache2              paquet, binaire et service Debian/Ubuntu
```

Apache is primarily an HTTP server extensible via modules. It can notably:

- serve static files;
- terminate TLS for HTTPS;
- host multiple sites with VirtualHost;
- act as a reverse proxy;
- distribute requests among multiple backends;
- serve applications using FastCGI, WSGI, or CGI;
- apply authentication and authorization;
- compress and cache responses;
- produce detailed access and error logs;
- expose HTTP/2 with `mod_http2`.

Apache is not necessarily the best choice for all projects. Nginx, Caddy, HAProxy, Envoy, or a reverse proxy provided by a cloud platform may be more suitable depending on the goals. The right criterion is the architecture to build, not the popularity of the tool.

# 2. Mental Model of a Request

A simplified request follows a processing chain of this type:

```text
client
  │
  │ TCP 80/443
  ▼
Apache
  │
  ├── choix IP/port
  ├── choix du VirtualHost
  ├── TLS éventuel
  ├── traduction URL → ressource/backend
  ├── authentification
  ├── autorisation
  ├── filtres / réécriture / en-têtes
  ├── contenu local ou proxy
  └── journalisation
  │
  ▼
réponse HTTP
```

To diagnose an issue, you need to know **at which step** it occurs.

Examples:

- DNS error: Apache may never be reached;
- TLS error: the HTTPS VirtualHost or certificate is likely at fault;
- `403`: authorization or filesystem permissions are probable;
- `404`: URL/path mapping or the application may be at fault;
- `502`/`503`: the backend of a reverse proxy is often unavailable;
- `500`: configuration, a module, or the application has failed.

# 3. Installed Version vs. Upstream Version

Display the version of the binary:

```bash
apache2 -v
```

Or:

```bash
apache2ctl -v
```

Display compilation parameters:

```bash
apache2ctl -V
```

Display loaded modules:

```bash
apache2ctl -M
```

> [!warning] Do not naively compare version numbers
> An Ubuntu or Debian package may retain a given branch number while receiving backported security fixes. To determine if a vulnerability is fixed, consult the distribution's security advisories and package changelog, not just the upstream version page.

Debian/Ubuntu information:

```bash
dpkg -l apache2 apache2-bin
apt policy apache2
apt changelog apache2
```

# 4. Installation on Debian and Ubuntu

Update the package index:

```bash
sudo apt update
```

Install Apache:

```bash
sudo apt install apache2
```

Check the service:

```bash
systemctl status apache2 --no-pager
```

Check network listening:

```bash
sudo ss -ltnp | grep -E ':(80|443)\b'
```

Test locally:

```bash
curl -I http://127.0.0.1/
```

Ports 80/TCP and 443/TCP must also be allowed by the firewall when they need to be accessible from the network.

# 5. Debian/Ubuntu Directory Structure

Debian/Ubuntu configuration is organized into fragments:

```text
/etc/apache2/
├── apache2.conf
├── envvars
├── ports.conf
├── conf-available/
├── conf-enabled/
├── mods-available/
├── mods-enabled/
├── sites-available/
└── sites-enabled/
```

Main roles:

| Location | Role |
|---|---|
| `/etc/apache2/apache2.conf` | main global configuration |
| `/etc/apache2/ports.conf` | listening ports |
| `sites-available/` | available VirtualHosts |
| `sites-enabled/` | enabled VirtualHosts via symbolic links |
| `mods-available/` | available modules and their configuration |
| `mods-enabled/` | enabled modules |
| `conf-available/` | available global fragments |
| `conf-enabled/` | enabled global fragments |

This organization is **specific to Debian/Ubuntu packages**. Upstream documentation using `httpd.conf` or an RPM distribution may present a different directory structure.

# 6. Essential Debian/Ubuntu Commands

Enable a site:

```bash
sudo a2ensite example.com.conf
```

Disable a site:

```bash
sudo a2dissite example.com.conf
```

Enable a module:

```bash
sudo a2enmod ssl
```

Disable a module:

```bash
sudo a2dismod autoindex
```

Enable a global configuration:

```bash
sudo a2enconf security
```

Disable a configuration:

```bash
sudo a2disconf nom
```

These commands primarily manipulate symbolic links between `*-available` and `*-enabled` directories.

# 7. Always Test Before Reloading

Test syntax:

```bash
sudo apache2ctl configtest
```

Expected result:

```text
Syntax OK
```

List VirtualHosts recognized by Apache:

```bash
sudo apache2ctl -S
```

List modules:

```bash
sudo apache2ctl -M
```

Then perform a graceful reload:

```bash
sudo systemctl reload apache2
```

Or:

```bash
sudo apache2ctl graceful
```

> [!tip] Administration Workflow
> Always prefer: **modify → `configtest` → inspect diff → reload → test → check logs**.

A `restart` stops then restarts the service. A `reload`/`graceful` attempts to apply the configuration without abruptly interrupting ongoing connections.

# 8. Ports and `Listen` Directive

The usual Debian/Ubuntu file is:

```text
/etc/apache2/ports.conf
```

Example:

```apache
Listen 80

<IfModule ssl_module>
    Listen 443
</IfModule>
```

`Listen` indicates **where Apache accepts connections**. A `<VirtualHost *:443>` block does not open port 443 by itself if no `Listen 443` exists.

Verify:

```bash
sudo ss -ltnp
```

# 9. VirtualHost: Hosting Multiple Sites

Apache can select a site based on the address/port pair and the requested HTTP host name.

Minimal example:

```apache
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com

    DocumentRoot /srv/www/example.com/public

    ErrorLog ${APACHE_LOG_DIR}/example.com-error.log
    CustomLog ${APACHE_LOG_DIR}/example.com-access.log combined
</VirtualHost>
```

An explicit `ServerName` is strongly recommended.

The first VirtualHost loaded for an address/port typically serves as a fallback when no name matches. On Debian/Ubuntu, the `000-default.conf` site is named this way to be loaded early.

Inspect the actual order:

```bash
sudo apache2ctl -S
```

# 10. Local Lab Hostname Resolution

For testing without public DNS, use a documentation address, for example:

```text
192.0.2.10 example.test
```

On the client's `/etc/hosts`:

```text
192.0.2.10 example.test
```

Then test:

```bash
curl -v http://example.test/
```

To test a VirtualHost without modifying `/etc/hosts`:

```bash
curl -v -H 'Host: example.test' http://192.0.2.10/
```

For HTTPS, the name also participates in SNI and certificate validation; a simple `Host` header is not always sufficient. `curl --resolve` is often more useful:

```bash
curl --resolve example.com:443:192.0.2.10 https://example.com/
```

# 11. Document Root and Permissions

Create a directory structure:

```bash
sudo install -d -o root -g www-data -m 0750 /srv/www/example.com
sudo install -d -o root -g www-data -m 0750 /srv/www/example.com/public
```

Create a file:

```bash
printf '%s\n' '<h1>example.com</h1>' | \
  sudo tee /srv/www/example.com/public/index.html >/dev/null
```

The daemon must be able to **traverse** all parent directories and read served files.

Examine each component:

```bash
namei -l /srv/www/example.com/public/index.html
```

> [!warning] Avoid `chmod -R 777`
> A `403` error is not fixed by granting universal write permissions. Precisely identify the process account, POSIX permissions, any ACLs, and confinement mechanisms.

# 12. `<Directory>` Block and Apache 2.4 Authorization

On Apache 2.4:

```apache
<Directory /srv/www/example.com/public>
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

`Require all granted` grants access to this resource at the Apache level.

The older syntax:

```apache
Order allow,deny
Allow from all
```

belongs to the Apache 2.2 model. The `mod_access_compat` module may maintain compatibility in some environments, but **modern configuration must use `Require`**.

Examples:

```apache
Require all granted
```

```apache
Require all denied
```

```apache
Require ip 192.0.2.0/24
```

Multiple conditions:

```apache
<RequireAny>
    Require ip 192.0.2.0/24
    Require ip 2001:db8::/32
</RequireAny>
```

# 13. `Options`: Do not enable more than necessary

Reasonable example for a static directory:

```apache
Options -Indexes +FollowSymLinks
```

`Indexes` enables automatic generation of a file list when no index file is found. This can expose unexpected files and should only be enabled intentionally.

Explicitly disable:

```apache
Options -Indexes
```

`ExecCGI` should only be enabled where CGI execution is genuinely required.

# 14. `.htaccess`: Useful but not default

`AllowOverride` determines whether Apache searches for and accepts `.htaccess` files.

For a server you administer yourself:

```apache
AllowOverride None
```

is generally preferable:

- centralized configuration;
- fewer file reads in the directory tree;
- simpler review;
- fewer delegated capabilities to content users.

If an application requires `.htaccess`, limit allowed categories rather than enabling it indiscriminately:

```apache
AllowOverride All
```

Consult the application and Apache documentation to precisely select necessary overrides.

# 15. Modules

Apache is modular.

List loaded modules:

```bash
apache2ctl -M
```

Common examples:

```text
ssl            TLS
http2          HTTP/2
headers        modification d'en-têtes
rewrite        réécriture d'URL
proxy          infrastructure proxy
proxy_http     backend HTTP/1.1
proxy_fcgi     FastCGI
proxy_wstunnel WebSocket historique/spécifique
status         état interne du serveur
deflate        compression gzip/deflate
brotli         compression Brotli si disponible
```

Enable multiple modules:

```bash
sudo a2enmod ssl headers proxy proxy_http
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Security principle: **disable unnecessary functions**, especially rarely used modules that increase the attack surface.

# 16. MPM: How Apache handles connections

The **Multi-Processing Modules** determine the concurrency model.

Classic MPMs in the 2.4 branch include:

- `mpm_event`;
- `mpm_worker`;
- `mpm_prefork`.

Display the active MPM:

```bash
apache2ctl -V | grep -i 'Server MPM'
```

On a modern server using PHP-FPM or primarily acting as a reverse proxy, **`event` is generally the best starting point**.

`prefork` remains necessary in some historical scenarios with non-thread-safe modules, but should not be chosen solely out of habit.

> [!important] MPM and PHP
> The older `mod_php` model long led to using `mpm_prefork`. For new deployments, PHP-FPM via FastCGI typically allows keeping `mpm_event` while separating the PHP lifecycle from Apache's.

# 17. MPM Configuration

Available parameters depend on the MPM.

Examples of concepts:

```text
ServerLimit
StartServers
ThreadsPerChild
MinSpareThreads
MaxSpareThreads
MaxRequestWorkers
MaxConnectionsPerChild
```

Do not copy blog values without measuring: optimal capacity depends on factors including:

- RAM;
- process/thread memory consumption;
- request duration;
- static or dynamic load;
- backend latency;
- file descriptor limits.

First observe:

```bash
ps -o pid,ppid,rss,cmd -C apache2
systemctl status apache2
```

# 18. HTTPS: What TLS Provides

HTTPS is HTTP transported over a TLS-protected connection.

TLS primarily provides:

- confidentiality;
- integrity;
- server authentication via certificate;
- optionally client authentication with mTLS.

A certificate contains a **public key** and identity/signature information. The **private key remains in a separate, secret file**.

The outdated phrasing "X.509 certificate in the form of a private key and a private key" is therefore incorrect.

# 19. Enable TLS

On Debian/Ubuntu:

```bash
sudo a2enmod ssl
sudo apache2ctl configtest
sudo systemctl reload apache2
```

A minimal HTTPS VirtualHost:

```apache
<VirtualHost *:443>
    ServerName example.com
    DocumentRoot /srv/www/example.com/public

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/example.com/privkey.pem

    <Directory /srv/www/example.com/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/example.com-error.log
    CustomLog ${APACHE_LOG_DIR}/example.com-access.log combined
</VirtualHost>
```

Never publish the private key in a Git repository.

# 20. ACME and Let's Encrypt

For a public Internet service, ACME automation is generally preferable to manual certificate generation.

Ubuntu 2026 documentation recommends Certbot as the ACME client for Let's Encrypt.

Ubuntu installation documented:

```bash
sudo snap install --classic certbot
```

Obtain/configuration via the Apache plugin:

```bash
sudo certbot --apache -d example.com -d www.example.com
```

The domain must be genuinely controlled, and the ACME challenge must be accessible according to the chosen method.

Test renewal:

```bash
sudo certbot renew --dry-run
```

> [!warning] Self-signed certificate
> A self-signed certificate may be suitable for a lab or a managed internal PKI. It is not a transparent substitute for a public trust chain for a website intended for regular browsers.

# 21. Do not copy old cryptographic suites

An old note previously included:

```apache
SSLCipherSuite ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP
```

This configuration must be **removed**: it references SSLv2, RC4, `LOW` classes, export, and other historical choices incompatible with a modern TLS policy.

For a current installation:

1. use a maintained Apache/OpenSSL version;
2. keep the safe values provided by the distribution when no specific need exists;
3. if customizing, test with actual compatibility requirements;
4. prefer TLS 1.2 and TLS 1.3 for a modern service when the client base allows;
5. monitor distribution and security authority recommendations.

Explicit example, to be adapted to the context:

```apache
SSLProtocol -all +TLSv1.2 +TLSv1.3
```

The management of TLS 1.3 suites depends on OpenSSL and is not identical to that of older suites configured via `SSLCipherSuite`.

# 22. Redirect HTTP to HTTPS

A separate, clear VirtualHost:

```apache
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com

    Redirect permanent / https://example.com/
</VirtualHost>
```

The module used for `Redirect` is `mod_alias`, which is loaded in common installations.

For complex rules, `mod_rewrite` may be necessary, but a rewrite engine should not be used when `Redirect` suffices.

# 23. HSTS

HSTS instructs the browser to use HTTPS for a domain for a specified duration.

Enable `headers`:

```bash
sudo a2enmod headers
```

Example for use **only in the HTTPS VirtualHost**:

```apache
Header always set Strict-Transport-Security "max-age=31536000"
```

`includeSubDomains` and `preload` have stronger consequences: do not add them without verifying that **all** subdomains are permanently available over HTTPS.

> [!warning] HSTS is persistent in the browser
> An HSTS configuration error can make a site or its subdomains difficult to access until the policy expires. Start with a short duration during a controlled deployment.

# 24. Security Headers

With `mod_headers`, you can add HTTP policies.

Example starting point:

```apache
Header always set X-Content-Type-Options "nosniff"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
```

A **Content-Security-Policy** must be designed for the actual application. It is dangerous to copy a complex CSP without understanding the scripts, styles, frames, and origins the application depends on.

The following headers are not substitutes for fixing application vulnerabilities:

- CSP;
- HSTS;
- `X-Content-Type-Options`;
- `Referrer-Policy`.

They form a complementary defense.

# 25. HTTP/2

Apache 2.4 provides HTTP/2 via `mod_http2`.

Enable:

```bash
sudo a2enmod http2
```

In the VirtualHost TLS:

```apache
Protocols h2 http/1.1
```

Test:

```bash
curl -I --http2 https://example.com/
```

See the negotiated protocol:

```bash
curl -sv --http2 https://example.com/ -o /dev/null
```

For high-concurrency HTTP/2 deployments, `mpm_event` is generally preferred over `prefork`.

> [!note] HTTP/3
> Do not assume that the presence of HTTP/2 means Apache 2.4 automatically exposes HTTP/3/QUIC. Support, modules, and maturity must be verified for the actually deployed version before making any claims.

# 26. Serving PHP: Prefer PHP-FPM for New Deployments

Install the components appropriate for the distribution's PHP version, for example:

```bash
sudo apt install php-fpm
```

The exact name of the socket depends on the installed version:

```bash
ls -l /run/php/
```

Activate the necessary modules:

```bash
sudo a2enmod proxy_fcgi setenvif
```

On Debian/Ubuntu, a PHP-FPM configuration helper can be installed via the relevant PHP package. A conceptual configuration looks like:

```apache
<FilesMatch \.php$>
    SetHandler "proxy:unix:/run/php/php-fpm.sock|fcgi://localhost/"
</FilesMatch>
```

Do not literally copy `php-fpm.sock` if this socket does not exist. Verify the FPM pool file and `/run/php/`.

Advantages of separating Apache and PHP-FPM:

- Apache can maintain an MPM suited to concurrency;
- PHP has its own pools and limits;
- Unix identities and PHP resources can be managed separately;
- a PHP restart does not necessarily require a full web server restart.

# 27. Reverse proxy HTTP

Apache can expose a service that listens only locally or on a private network.

Architecture:

```text
Internet
   │
   │ HTTPS
   ▼
Apache :443
   │
   │ HTTP local
   ▼
application :8000
```

Activate modules:

```bash
sudo a2enmod proxy proxy_http
```

Example:

```apache
<VirtualHost *:443>
    ServerName app.example.com

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/app.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/app.example.com/privkey.pem

    ProxyRequests Off
    ProxyPass        / http://127.0.0.1:8000/
    ProxyPassReverse / http://127.0.0.1:8000/

    ErrorLog ${APACHE_LOG_DIR}/app.example.com-error.log
    CustomLog ${APACHE_LOG_DIR}/app.example.com-access.log combined
</VirtualHost>
```

`ProxyPassReverse` rewrites certain headers emitted by the backend so they match the public URL.

> [!warning] `ProxyRequests On`
> `ProxyRequests On` enables the **forward proxy** role. This is unnecessary for a reverse proxy, and an open forward proxy on the Internet can be severely abused. For a standard reverse proxy: `ProxyRequests Off`.

# 28. Properly Forward the Scheme and Client Address

An application behind a reverse proxy often needs to know:

- the public hostname;
- the public scheme `https`;
- the client address;
- optionally, the external port.

Apache typically adds/completes `X-Forwarded-For` in the proxy context. Other headers like:

```apache
RequestHeader set X-Forwarded-Proto "https"
```

are also encountered.

However, trust in `X-Forwarded-*` headers must be explicitly defined on the application side. An application should not blindly accept values directly provided by an untrusted client.

For multi-proxy architectures, explicitly document the trust chain.

# 29. `ProxyPreserveHost`

By default, Apache may use the backend's hostname for the `Host` header sent to the backend.

Some applications require the original public hostname:

```apache
ProxyPreserveHost On
```

This choice is not universal. It's important to understand how the application routes requests and constructs its absolute URLs.

# 30. Reverse Proxy to a Unix Socket

A local backend can listen on a Unix socket instead of a TCP port.

Conceptual example:

```apache
ProxyPass / unix:/run/myapp/app.sock|http://localhost/
ProxyPassReverse / http://localhost/
```

The Apache account must have access to the socket and its parent directories.

Socket permissions should be managed by the backend service, not manually adjusted after each restart.

# 31. WebSocket

Modern Apache versions can proxy the necessary protocol upgrades for WebSocket in many scenarios via `mod_proxy_http`. `mod_proxy_wstunnel` also exists for this historical/specific purpose.

Before adding complex rules:

1. verify the Apache version;
2. consult the `mod_proxy_http`/`mod_proxy_wstunnel` documentation;
3. verify the exact WebSocket path;
4. test the `Upgrade` header;
5. examine Apache and backend logs.

Avoid copying outdated tutorial rewrite rules when a simple modern `ProxyPass` suffices.

# 32. HTTP/2 to a Backend

The `mod_proxy_http2` module enables HTTP/2 proxy connections using schemes `h2://` and `h2c://`.

Example:

```apache
ProxyPass /app h2://backend.example.net/
ProxyPassReverse /app https://backend.example.net/
```

This does not mean HTTP/2 should be used everywhere between reverse proxy and backend. On a local machine or small private network, HTTP/1.1 with keep-alive is often sufficient. Measure before adding complexity.

# 33. Load Balancing

Apache can group multiple backends:

```apache
<Proxy "balancer://appcluster">
    BalancerMember "http://10.0.0.11:8000"
    BalancerMember "http://10.0.0.12:8000"
</Proxy>

ProxyPass        / balancer://appcluster/
ProxyPassReverse / balancer://appcluster/
```

Typical modules:

```bash
sudo a2enmod proxy proxy_http proxy_balancer lbmethod_byrequests
```

The choice of load balancing mode, health checks, affinity, and failover depends on the application.

For complex architectures, a specialized platform like HAProxy, Envoy, or a cloud load balancer may become preferable.

# 34. Proxy Timeouts

A long request should not lead to blindly increasing all server timeouts.

Local adjustments can be made:

```apache
ProxyPass /api http://127.0.0.1:8000/api timeout=30
```

Or using:

```apache
ProxyTimeout 30
```

Questions to ask before increasing a timeout:

- is the backend slow or blocked?
- should the operation become asynchronous?
- is a database waiting for a lock?
- is an external dependency unavailable?
- does the client really need to keep an HTTP connection open?

# 35. URL Rewriting with `mod_rewrite`

Enable:

```bash
sudo a2enmod rewrite
```

Simple example:

```apache
RewriteEngine On
RewriteRule ^/old/(.*)$ /new/$1 [R=301,L]
```

For a simple redirect, prefer:

```apache
Redirect permanent /old/ /new/
```

`mod_rewrite` becomes useful when the condition depends on multiple request attributes.

Inspect with a temporary, cautious trace level:

```apache
LogLevel warn rewrite:trace3
```

Do not leave verbose tracing enabled unnecessarily in production.

# 36. `Alias`

`Alias` allows mapping a URL to a directory not under `DocumentRoot`.

```apache
Alias /downloads/ /srv/downloads/

<Directory /srv/downloads>
    Options -Indexes
    AllowOverride None
    Require all granted
</Directory>
```

URL mapping and filesystem authorization are two distinct topics. Do not forget the appropriate `<Directory>` block.

# 37. Index Files

The `DirectoryIndex` directive defines the files to be searched for:

```apache
DirectoryIndex index.html index.php
```

Do not add a long list of historical names "just in case."

Check which module provides the directive and what distribution configuration is already active.

# 38. MIME Types

Apache associates file extensions with MIME types.

A wrong `Content-Type` value can break a browser or create security risks when combined with user content.

Inspect:

```bash
curl -I https://example.com/app.js
```

Expected response, for example:

```text
Content-Type: text/javascript
```

or a JavaScript-compatible value depending on the server/application.

Avoid arbitrarily using `application/octet-stream` for all web content.

# 39. Compression

For text content, Apache can compress responses.

Gzip/deflate:

```bash
sudo a2enmod deflate
```

Brotli when the module is provided:

```bash
sudo a2enmod brotli
```

Compression consumes CPU and does not benefit all formats equally.

Do not unnecessarily recompress:

- JPEG;
- PNG;
- WebP;
- AVIF;
- ZIP;
- already compressed archives.

Test:

```bash
curl -I -H 'Accept-Encoding: br, gzip' https://example.com/style.css
```

# 40. Browser Cache

For versioned assets by name:

```text
app.8f31c2.js
style.a91be0.css
```

a long cache duration can be set.

Example with `mod_expires`:

```bash
sudo a2enmod expires
```

```apache
ExpiresActive On
ExpiresByType text/css "access plus 1 year"
ExpiresByType application/javascript "access plus 1 year"
```

This is only correct if URLs change when the content changes.

For a mutable `index.html`, a shorter policy or revalidation may be preferable.

# 41. ETag and Conditional Validation

HTTP provides mechanisms such as:

```text
ETag
Last-Modified
If-None-Match
If-Modified-Since
```

They allow a response:

```text
304 Not Modified
```

without sending the full body.

Do not reflexively disable ETags due to outdated tutorials related to server farms. First understand how the resource is served and what cache is used.

# 42. Basic Authentication

For a small admin area protected by TLS:

```bash
sudo htpasswd -c /etc/apache2/htpasswd-admin alice
```

Configuration:

```apache
<Location /admin>
    AuthType Basic
    AuthName "Administration"
    AuthUserFile /etc/apache2/htpasswd-admin
    Require valid-user
</Location>
```

> [!warning] Basic is not encryption
> HTTP Basic transmits a secret encoded in every authenticated request. Use **HTTPS** and strictly protect the password file.

For a modern multi-user application, an OIDC/SAML identity provider or application-level authentication may be more appropriate.

# 43. Allow an IP Range

Example:

```apache
<Location /internal>
    Require ip 192.0.2.0/24
</Location>
```

With IPv6:

```apache
<Location /internal>
    <RequireAny>
        Require ip 192.0.2.0/24
        Require ip 2001:db8::/32
    </RequireAny>
</Location>
```

Behind an intermediate reverse proxy, Apache may see the proxy's IP instead of the client's. In this case, properly configure `mod_remoteip` and **only trust known proxies**.

# 44. `mod_remoteip`

Enable:

```bash
sudo a2enmod remoteip
```

The module can replace the internal client address with the address forwarded by a trusted proxy.

Conceptual example:

```apache
RemoteIPHeader X-Forwarded-For
RemoteIPTrustedProxy 10.0.0.0/8
```

Never trust `X-Forwarded-For` from any source: otherwise, the client can forge its address and bypass logging or IP-based controls.

# 45. Access Logs

Typical configuration:

```apache
CustomLog ${APACHE_LOG_DIR}/example.com-access.log combined
```

The `combined` format includes:

- Client IP;
- date;
- request;
- HTTP status code;
- size;
- referer;
- user-agent.

Follow:

```bash
sudo tail -f /var/log/apache2/example.com-access.log
```

Do not forget data protection: logs may contain IP addresses, paths, parameters, credentials, or other sensitive data.

# 46. Error Logs

Example:

```apache
ErrorLog ${APACHE_LOG_DIR}/example.com-error.log
```

Check:

```bash
sudo tail -n 100 /var/log/apache2/example.com-error.log
```

With systemd:

```bash
journalctl -u apache2 -n 100 --no-pager
```

The systemd journal is particularly useful for:

- startup failures;
- modules that cannot be loaded;
- ports already in use;
- permission errors;
- errors detected by systemd before the site logs are opened.

# 47. Log Levels

The global level can be set with `LogLevel`.

Example:

```apache
LogLevel warn
```

A module can be temporarily increased:

```apache
LogLevel warn proxy:debug
```

Or:

```apache
LogLevel warn rewrite:trace3
```

> [!warning] Sensitive data
> The `debug`/`trace` levels can produce a large amount of data and sometimes expose information that should not be retained. Use them selectively and temporarily.

# 48. Log rotation

On Debian/Ubuntu, `logrotate` typically manages Apache log files.

Inspect:

```bash
cat /etc/logrotate.d/apache2
```

Never abruptly delete a large log file in the hope of immediately freeing space: a process might still have the descriptor open.

Diagnose:

```bash
sudo lsof +L1
```

See also [[Watchdog espace disque]].

# 49. `mod_status`

`mod_status` exposes information about server activity.

Enable:

```bash
sudo a2enmod status
```

Strictly limit access:

```apache
<Location /server-status>
    SetHandler server-status
    Require local
</Location>
```

Then:

```bash
curl http://127.0.0.1/server-status?auto
```

Do not unnecessarily expose `server-status` to the public: it reveals operational information.

# 50. Metrics and monitoring

Useful signals include:

```text
requêtes/s
latence
codes 2xx/3xx/4xx/5xx
connexions actives
workers occupés/libres
CPU
RAM
fichiers ouverts
saturation backend
expiration certificats
espace disque des logs
```

`mod_status` can feed an exporter or monitoring platform.

An alert should answer an operational question. Example:

```text
> 5 % de 5xx pendant 10 minutes
```

is often more useful than:

```text
Apache utilise 30 % de CPU
```

without context.

# 51. Useful HTTP codes for diagnostics

| Code | Typical interpretation |
|---:|---|
| `200` | success |
| `301`/`308` | permanent redirect |
| `302`/`307` | temporary redirect |
| `304` | valid cache, no body sent |
| `400` | invalid request |
| `401` | authentication required/failure |
| `403` | access denied |
| `404` | resource not found |
| `405` | method not allowed |
| `413` | request body too large |
| `429` | too many requests, typically from application/proxy |
| `500` | internal server error |
| `502` | bad response from backend |
| `503` | service unavailable |
| `504` | backend/gateway timeout |

The code alone does not identify the cause. Check logs and reproduce with `curl -v`.

# 52. `curl` as a diagnostic tool

Headers only:

```bash
curl -I https://example.com/
```

Verbose:

```bash
curl -v https://example.com/
```

Force DNS resolution:

```bash
curl --resolve example.com:443:192.0.2.10 https://example.com/
```

Display only the status:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com/
```

Measure some timings:

```bash
curl -sS -o /dev/null \
  -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} total=%{time_total}\n' \
  https://example.com/
```

# 53. TLS diagnostics with OpenSSL

Display the presented certificate:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null
```

Extract information:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

The `-servername` parameter is essential when multiple certificates are selected via SNI.

# 54. SNI

SNI allows the client to indicate the requested name during the TLS handshake.

This enables hosting multiple HTTPS sites on the same IP address:

```text
203.0.113.10
 ├── a.example.com → certificat A
 └── b.example.com → certificat B
```

Modern web clients support SNI.

Verify selection:

```bash
openssl s_client -connect 203.0.113.10:443 -servername a.example.com </dev/null
```

# 55. mTLS

TLS can also authenticate a client using a certificate.

Conceptually:

```apache
SSLVerifyClient require
SSLVerifyDepth 2
SSLCACertificateFile /etc/apache2/client-ca.pem
```

mTLS may be relevant for:

- Machine-to-machine APIs;
- Highly controlled administration;
- Internal infrastructures;
- B2B integrations.

However, it adds client certificate lifecycle management. Do not deploy it without a process for issuance, revocation, rotation, and recovery.

# 56. OCSP stapling

Apache/mod_ssl can present an OCSP stapled response during the handshake so the client does not need to query the CA responder directly.

Configuration depends on the certificate chain and the capabilities of the OpenSSL environment.

Before enabling:

- check the documentation for the installed `mod_ssl` version;
- verify that the CA provides OCSP;
- monitor stapling errors;
- do not confuse stapling with full PKI validation.

# 57. Disable unnecessary information

Debian/Ubuntu typically provides a `security.conf` fragment.

Common directives:

```apache
ServerTokens Prod
ServerSignature Off
```

These limit certain information displayed in responses/error pages.

> [!important] This is not a primary protection
> Hiding a version does not prevent an attack. The main goal remains: security patches, minimal surface, isolation, correct configuration, and monitoring.

# 58. HTTP methods

An application may want to restrict certain methods on a resource.

Example:

```apache
<LimitExcept GET POST>
    Require all denied
</LimitExcept>
```

But be careful: arbitrarily blocking `OPTIONS`, `HEAD`, WebDAV, or other methods can break a protocol or an API.

Define the policy according to the actual functional need.

# 59. Limit Request Size

Apache has limits such as `LimitRequestBody`.

Example:

```apache
LimitRequestBody 10485760
```

Here approximately 10 MiB.

A reverse proxy chain must be consistent:

```text
client
 ↓
CDN/WAF
 ↓
Apache
 ↓
application
```

If each layer has a different limit, the user may receive different errors depending on the path.

# 60. Timeouts and Slow Attacks

Clients can maintain slow connections and consume resources.

Apache provides mechanisms such as `mod_reqtimeout`.

Check its presence:

```bash
apache2ctl -M | grep reqtimeout
```

The configuration distributed by Debian/Ubuntu generally provides reasonable values.

Do not disable slow request protection solely to make a faulty client work without analyzing the cause.

# 61. KeepAlive

HTTP/1.x can reuse a TCP connection for multiple requests.

Directives:

```apache
KeepAlive On
MaxKeepAliveRequests 100
KeepAliveTimeout 5
```

The exact values must be adjusted to the load.

With `mpm_event`, inactive keep-alive connections are managed more efficiently than with historical architectures based on a process per connection.

# 62. Maximum Number of Workers

`MaxRequestWorkers` limits the number of requests processed simultaneously by workers.

A value too low:

```text
files d'attente
latence
503 éventuels
```

A value too high:

```text
pression mémoire
swap
OOM
latence globale
```

Size based on measurements, then gradually load.

# 63. File Descriptors

Each connection, log, or socket consumes kernel resources.

Inspect:

```bash
cat /proc/$(pgrep -o apache2)/limits
```

See the number of open files:

```bash
sudo lsof -p "$(pgrep -o apache2)" | wc -l
```

An error due to exhausted open files can cause symptoms that resemble a network outage or HTTP/2 issues.

# 64. Configuration File Security

Apache configuration files may contain:

- paths to private keys;
- proxy passwords;
- Basic auth secrets;
- internal names;
- backend addresses;
- tokens if the configuration is poorly designed.

Avoid storing secrets in plaintext in a public repository.

For TLS keys:

```bash
sudo stat /etc/letsencrypt/live/example.com/privkey.pem
```

The file must be accessible only to necessary accounts.

# 65. Do Not Serve Project Secrets

A common mistake is to define:

```apache
DocumentRoot /srv/myapp
```

when this directory also contains:

```text
.env
.git/
config/
backups/
private/
```

Prefer a dedicated public root:

```text
/srv/myapp/
├── app/
├── config/
├── secrets/
└── public/       ← DocumentRoot
```

Then:

```apache
DocumentRoot /srv/myapp/public
```

# 66. Explicit Protection of Hidden Files

Even with a good public root, you can add a defense-in-depth measure tailored to the project.

Example:

```apache
<FilesMatch "^\.ht">
    Require all denied
</FilesMatch>
```

Apache packages already include some of these protections.

For `.git`, `.env`, or backups, the best defense remains **not placing them under the public root**.

# 67. Symlinks

`FollowSymLinks` allows Apache to follow symbolic links.

A misconfigured link can cause resolution to escape the intended root.

Before enabling broadly:

- understand who can create links;
- protect target directories;
- avoid allowing untrusted users to control the served tree;
- check Unix permissions.

# 68. CGI

CGI launches or invokes a program to generate a response.

It is a historical mechanism but still usable.

Do not enable `ExecCGI` globally.

Limit to a specific directory if necessary:

```apache
<Directory /srv/www/cgi-bin>
    Options +ExecCGI -Indexes
    Require all granted
</Directory>
```

For modern persistent applications, FastCGI, WSGI, or an application server behind a reverse proxy are generally preferable.

# 69. WSGI

For Python, `mod_wsgi` can host a WSGI-compatible application.

On Ubuntu:

```bash
sudo apt install libapache2-mod-wsgi-py3
```

Another very common architecture is to run Gunicorn/uWSGI/etc. as a separate service and then use Apache as a reverse proxy.

Advantages of a separate service:

- distinct responsibilities;
- independent application deployment;
- isolation of Python environments;
- clearer diagnostics.

See application requirements before choosing.

# 70. Do not run the application as root

Apache starts with the necessary privileges for certain operations, and its workers then use an unprivileged account according to the distribution's configuration.

Backends must also operate with dedicated accounts and minimal rights.

Example systemd:

```ini
[Service]
User=myapp
Group=myapp
```

The fact that Apache is in front does not justify running the web application as root.

# 71. Reverse proxy and SSRF

A misconfigured reverse proxy can become a means to reach unexpected internal destinations.

Avoid dynamically building a proxy destination from unvalidated client input.

Conceptual risk:

```text
GET /proxy?url=http://169.254.169.254/...
```

or access to:

```text
127.0.0.1
réseau d'administration
services cloud metadata
sockets internes
```

A reverse proxy's destination should normally be defined by configuration and limited to known backends.

# 72. Forward proxy: risk of open proxy

A forward proxy allows a client to request Apache to fetch an arbitrary destination.

Dangerous configuration if open:

```apache
ProxyRequests On
```

An open proxy can be used for:

- masking attacks;
- bypassing restrictions;
- consuming your bandwidth;
- making your IP address appear as the source of abuse.

If the need is only for a reverse proxy:

```apache
ProxyRequests Off
```

# 73. Access to balancer administration

`balancer-manager` can modify certain load balancing parameters.

If enabled, restrict it strictly:

```apache
<Location /balancer-manager>
    SetHandler balancer-manager
    Require local
</Location>
```

Do not expose this interface publicly without authentication and appropriate network policies.

# 74. CORS

CORS is a policy applied by browsers for certain cross-origin accesses.

Apache can add headers:

```apache
Header always set Access-Control-Allow-Origin "https://frontend.example.com"
```

However, CORS is often better defined by the application, as the decision depends on:

- the origin;
- the method;
- credentials;
- headers;
- the resource.

> [!warning] `*` + credentials
> CORS rules have specific constraints. Do not use `Access-Control-Allow-Origin: *` as a universal solution, especially for authenticated requests.

# 75. CSP

A Content-Security-Policy can reduce the impact of certain browser-side injections.

Start possibly in report-only mode:

```apache
Header always set Content-Security-Policy-Report-Only "default-src 'self'"
```

Then observe and adjust.

A realistic policy may require:

- `script-src`;
- `style-src`;
- `img-src`;
- `connect-src`;
- `frame-ancestors`;
- nonces or hashes.

Avoid making the policy ineffective with a very permissive set solely to eliminate console errors.

# 76. Cookies and reverse proxy

Apache can rewrite certain cookie attributes from a backend using `ProxyPassReverseCookie*` directives.

Examples of needs:

```text
backend: internal.example
public: app.example.com
```

or:

```text
backend path: /
public path: /app/
```

Version 2.4.68 specifically includes security fixes related to certain proxy/cookie functions. This illustrates why modules actually in use must remain up to date.

# 77. Security updates

On Debian/Ubuntu:

```bash
sudo apt update
apt list --upgradable
```

Candidate version:

```bash
apt policy apache2
```

After an update:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Depending on the nature of the update, a full process restart may be required to load new binaries/libraries.

Verify:

```bash
sudo needrestart
```

if the tool is installed.

# 78. Backup configuration

The elements to back up typically include:

```text
/etc/apache2/
/etc/letsencrypt/       selon stratégie de sauvegarde
fichiers applicatifs
configuration systemd des backends
secrets via un mécanisme approprié
```

The TLS private key imposes specific confidentiality requirements.

A configuration backup is only useful if restoration is tested.

# 79. Configuration under Git

You can version a **controlled copy** of the configuration, without secrets.

Example:

```text
infra/
└── apache/
    ├── sites-available/
    ├── conf-available/
    └── README.md
```

Possible pipeline:

```text
commit
  ↓
review
  ↓
test dans une VM/conteneur
  ↓
apache2ctl configtest
  ↓
déploiement
  ↓
reload
  ↓
smoke tests
```

Do not modify `/etc/apache2` via an uncontrolled `git pull` in production.

# 80. Idempotence and configuration management

For multiple servers, use a configuration management tool:

- Ansible;
- Salt;
- Puppet;
- Chef;
- system image;
- other declarative mechanism.

Logical Ansible example:

```text
installer apache2
activer modules
copier VirtualHost
valider config
notifier reload
```

Reload must be triggered only when the configuration changes and **after validation**.

# 81. Apache in a container

A container changes the file organization and lifecycle, but not the HTTP concepts.

Best practices:

- versioned image;
- explicitly injected configuration;
- Apache process running in the foreground;
- logs accessible at runtime;
- secrets provided by the platform's secret mechanism;
- filesystem as immutable as possible;
- relevant healthcheck.

Do not use a container as justification to ignore Apache/OpenSSL patches.

# 82. Apache behind another reverse proxy

Common architecture:

```text
Internet
  ↓
CDN / LB / WAF
  ↓
Apache
  ↓
application
```

Essential questions:

- who terminates TLS?
- who adds `X-Forwarded-For` or `Forwarded`?
- which proxies does Apache trust?
- how does the application retrieve the public scheme?
- where is the size limit applied?
- where is HTTPS redirection performed?
- who generates the correlation ID?

Double redirects and HTTP↔HTTPS loops often stem from a poorly modeled proxy chain.

# 83. Standard header `Forwarded`

HTTP also defines the standard header:

```text
Forwarded: for=192.0.2.60;proto=https;host=example.com
```

In practice, `X-Forwarded-*` headers remain widely used.

The key point is not the header name, but **the trust boundary**: a value from a known proxy may have a different meaning than the same value injected by an Internet client.

# 84. Request identification and correlation

To diagnose a distributed architecture, use a request/correlation ID.

Conceptual example:

```text
X-Request-ID: 9d3f...
```

The same ID must appear in:

```text
Apache
backend
traces
logs applicatifs
```

This makes it possible to trace a request end-to-end.

Do not automatically treat an ID provided by a client as trustworthy without a validation/generation strategy.

# 85. `graceful` and zero-downtime deployment

After validation:

```bash
sudo apache2ctl graceful
```

Apache asks old workers to finish current connections and starts new workers with the reloaded configuration.

Then verify:

```bash
systemctl status apache2 --no-pager
journalctl -u apache2 --since '-2 min' --no-pager
curl -fsS https://example.com/ >/dev/null
```

A successful reload at the systemd level does not prove the backend application responds correctly: perform smoke tests.

# 86. Safe modification procedure

Before:

```bash
sudo cp -a /etc/apache2/sites-available/example.com.conf \
  /etc/apache2/sites-available/example.com.conf.bak
```

Modify, then:

```bash
sudo apache2ctl configtest
sudo apache2ctl -S
sudo systemctl reload apache2
```

Test:

```bash
curl -fsSI https://example.com/
```

Check:

```bash
journalctl -u apache2 --since '-5 min' --no-pager
```

If configuration is managed via Git/Ansible, prefer rolling back the source of truth over accumulating `.bak` files.

# 87. Error: `Address already in use`

Symptom: Apache fails to start and reports the port is already in use.

Search for:

```bash
sudo ss -ltnp | grep -E ':(80|443)\b'
```

Or:

```bash
sudo lsof -iTCP:80 -sTCP:LISTEN
sudo lsof -iTCP:443 -sTCP:LISTEN
```

Possible causes:

- Nginx already running;
- old Apache not managed by systemd;
- application listening directly on 443;
- duplicate `Listen`/instance;
- container publishing the same port.

# 88. Error `403 Forbidden`

Checklist:

```bash
sudo apache2ctl -S
namei -l /srv/www/example.com/public/index.html
sudo tail -n 100 /var/log/apache2/example.com-error.log
```

Verify:

1. the correct VirtualHost;
2. `DocumentRoot`;
3. matching `<Directory>`;
4. `Require all granted`;
5. directory traversal permissions;
6. AppArmor/SELinux depending on distribution;
7. ACL;
8. absence of a more restrictive rule.

Do not start with `chmod 777`.

# 89. Error `404 Not Found`

Test the requested path:

```bash
curl -v https://example.com/chemin
```

Inspect:

```bash
sudo apache2ctl -S
```

Then distinguish:

```text
404 produit par Apache
vs
404 produit par le backend
```

A reverse proxy can perfectly forward a `404` generated by the application.

Temporarily adding a header or comparing logs can help identify the layer.

# 90. Error `500 Internal Server Error`

Immediately read:

```bash
sudo tail -n 100 /var/log/apache2/example.com-error.log
```

Typical causes:

- invalid `.htaccess`;
- disallowed directive in this context;
- CGI error;
- PHP error;
- missing module;
- permissions;
- backend application.

If Apache fails to start:

```bash
sudo apache2ctl configtest
journalctl -u apache2 -n 100 --no-pager
```

# 91. Error `502 Bad Gateway`

For a reverse proxy:

```bash
curl -v http://127.0.0.1:8000/
```

If the backend uses a socket:

```bash
sudo ss -lxnp
ls -l /run/myapp/
```

Then check:

```bash
sudo tail -n 100 /var/log/apache2/app.example.com-error.log
```

Common causes:

- backend stopped;
- wrong port;
- wrong socket;
- socket permission;
- backend closes the connection;
- TLS expected on one side but HTTP used on the other.

# 92. Error `503 Service Unavailable`

Possibilities:

- all backends are unavailable;
- worker pool saturated;
- application in maintenance;
- limitation by module;
- FastCGI service unavailable.

Check simultaneously:

```bash
systemctl status apache2
systemctl status myapp
curl -v http://127.0.0.1:8000/
```

and the logs of both services.

# 93. Error `504 Gateway Timeout`

Apache typically reaches the backend but does not receive a response within the expected time.

Do not limit yourself to:

```text
augmenter ProxyTimeout
```

Measure:

- application latency;
- database calls;
- external calls;
- queues;
- deadlocks;
- CPU/RAM saturation;
- number of backend workers.

# 94. Wrong certificate presented

Test:

```bash
openssl s_client -connect 192.0.2.10:443 -servername example.com </dev/null
```

Then:

```bash
sudo apache2ctl -S
```

Causes:

- `ServerName` missing or incorrect;
- wrong VirtualHost loaded first;
- wrong certificate path;
- SNI not provided during test;
- external proxy/CDN terminates TLS before Apache.

# 95. HTTPS redirection loop

Symptom:

```text
ERR_TOO_MANY_REDIRECTS
```

Typical architecture:

```text
client --HTTPS--> load balancer --HTTP--> Apache/app
```

If the application believes it receives HTTP, it redirects to HTTPS; the load balancer returns to internal HTTP; loop.

Solution: properly forward and **trust the public scheme**, for example via `X-Forwarded-Proto`, with consistent framework configuration.

# 96. HTTP/2 not negotiated

Check:

```bash
apache2ctl -M | grep http2
```

Then:

```bash
apache2ctl -S
```

In the VirtualHost:

```apache
Protocols h2 http/1.1
```

Test:

```bash
curl -sv --http2 https://example.com/ -o /dev/null
```

Also verify the TLS/ALPN library and possible presence of an intermediate proxy.

# 97. Apache starts but wrong site responds

Central command:

```bash
sudo apache2ctl -S
```

It reveals:

- addresses/ports;
- order of VirtualHosts;
- `ServerName`;
- configuration source files.

List active sites:

```bash
ls -l /etc/apache2/sites-enabled/
```

Test the exact name with:

```bash
curl --resolve example.com:80:192.0.2.10 http://example.com/
```

# 98. DNS ≠ Apache

If:

```bash
dig example.com
```

does not point to the expected server, modifying Apache will not fix DNS.

Chain to verify:

```text
DNS
 ↓
routage / firewall / NAT
 ↓
port 80/443
 ↓
Apache
 ↓
VirtualHost
 ↓
contenu/backend
```

Test each layer separately.

# 99. Firewall

With UFW:

```bash
sudo ufw status verbose
```

Explicitly open only what is necessary:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

If the server does not need to expose plain HTTP, it may be relevant to open only 443, except for ACME/redirect needs. This depends on the architecture.

Do not forget:

- cloud firewall;
- security groups;
- NAT;
- box/router;
- local firewall.

# 100. AppArmor / SELinux

Depending on the distribution and active profiles, POSIX permissions are not the only policy.

Ubuntu widely uses AppArmor.

Status:

```bash
sudo aa-status
```

On a SELinux distribution:

```bash
getenforce
```

Do not globally disable a confinement mechanism to "see if it works" without analyzing denial logs.

# 101. Path resolution and `realpath`

When an alias or symbolic link is complex:

```bash
realpath /srv/www/example.com/public
namei -l /srv/www/example.com/public
```

This allows checking:

- actual target;
- parent permissions;
- mounts;
- broken links.

# 102. Configuration test in a pipeline

In a CI image or VM, load the configuration then:

```bash
apache2ctl configtest
```

You can also check:

```bash
apache2ctl -S
apache2ctl -M
```

And run HTTP tests:

```bash
curl -fsS http://127.0.0.1/health
```

For TLS:

```bash
curl -fkSs https://127.0.0.1/health
```

`-k` should only be used in a lab with deliberately untrusted certificates.

# 103. Liveness and readiness

In an orchestrator, distinguish:

```text
liveness  → le processus doit-il être redémarré ?
readiness → peut-il recevoir du trafic maintenant ?
```

Testing only the static Apache page may yield:

```text
Apache OK
backend mort
```

A useful readiness probe should optionally test the actual ability to serve the application, without triggering heavy or destructive operations.

# 104. Error pages

Apache can customize responses:

```apache
ErrorDocument 404 /errors/404.html
```

Do not make an error page dependent on a backend that might be the cause of the outage.

A local `503` page at the reverse proxy can be useful during application unavailability.

Avoid exposing:

- stack traces;
- internal paths;
- precise versions;
- secrets;
- SQL queries.

# 105. Maintenance

A proper maintenance mode can be managed:

- by the application;
- by a file/flag checked by `mod_rewrite`;
- by the load balancer;
- by the deployment system.

Objectives:

- return a `503`, not a false `200`;
- optionally provide `Retry-After`;
- allow necessary health checks to pass;
- permit administration from a secure network.

# 106. `503` with `Retry-After`

Conceptual example:

```apache
Header always set Retry-After "300" env=maintenance
```

A `Retry-After` informs the client of an approximate duration or date before retrying.

Coordinate this with how the maintenance mode is triggered.

# 107. Reverse proxy and paths

Be cautious with slashes:

```apache
ProxyPass /app/ http://127.0.0.1:8000/
```

does not have exactly the same semantics as an inconsistent combination of paths with/without a trailing `/`.

Always test:

```text
/app
/app/
/app/foo
```

and the redirects produced by the backend.

# 108. Do not mix URLs and filesystem

These contexts address different things:

```apache
<Directory /srv/www/example.com/public>
```

→ disk path.

```apache
<Location /admin>
```

→ URL space.

```apache
<FilesMatch "\.php$">
```

→ filename.

Choosing the right context avoids applying security rules in the wrong place.

# 109. Order of configuration sections

Apache merges directives from different contexts according to documented rules.

Unexpected behavior often comes from the combination of:

```text
<Directory>
.htaccess
<Files>
<Location>
VirtualHost
```

When authorization seems inconsistent, temporarily simplify the configuration and consult Apache's section merging rules in the documentation.

# 110. Apache environment variables

Commonly encountered:

```text
${APACHE_LOG_DIR}
```

On Debian/Ubuntu, some variables are defined in:

```text
/etc/apache2/envvars
```

Do not confuse:

- shell/systemd variables;
- Apache configuration variables;
- CGI variables;
- backend application environment variables.

# 111. `SetEnvIf` and conditional decisions

`mod_setenvif` allows setting variables based on request attributes.

Conceptual example:

```apache
SetEnvIf Request_URI "^/health$" healthcheck
```

These variables can then influence:

- logs;
- headers;
- authorization according to modules/context.

Do not build a complex business logic engine in Apache configuration if this logic belongs to the application.

# 112. Exclude health checks from logs

To reduce noise:

```apache
SetEnvIf Request_URI "^/health$" dontlog
CustomLog ${APACHE_LOG_DIR}/access.log combined env=!dontlog
```

This can be useful if a load balancer checks the route every second.

But keep a separate metric for health checks to know if probes fail.

# 113. Log processing time

A custom log format can include request duration.

Conceptual example:

```apache
LogFormat "%h %l %u %t \"%r\" %>s %b %D" timed
CustomLog ${APACHE_LOG_DIR}/access.log timed
```

`%D` allows observing service time in microseconds in Apache's historical syntax.

Check the `mod_log_config` documentation for exact fields in the used version.

# 114. JSON logs

For integration with Loki/ELK/OpenSearch, a structured format can be useful.

But JSON requires proper escaping of values.

Do not naively construct:

```text
{"ua":"<User-Agent brut>"}
```

if the field can contain characters that break JSON.

Use the logging capabilities available in the version or a collector agent capable of parsing a safe and stable format.

# 115. Log privacy

Avoid logging:

- passwords;
- `Authorization` tokens;
- session cookies;
- query string secrets;
- unnecessary personal data.

A URL like this:

```text
/reset?token=SECRET
```

may end up in logs, history, and analysis tools.

Design applications to transmit secrets in appropriate locations and minimize logging.

# 116. Certificate rotation

ACME automates issuance and renewal, but monitoring the mechanism's failure is required.

Check:

```bash
systemctl list-timers | grep -i certbot
```

or, depending on installation:

```bash
systemctl status snap.certbot.renew.timer
```

The exact command depends on the installation method.

Setting up alerts several days before expiration is a complementary defense.

# 117. Check Certificate Expiration

Local:

```bash
openssl x509 -in /etc/letsencrypt/live/example.com/cert.pem -noout -dates
```

Remote:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -enddate
```

For monitoring, calculate the remaining days and alert well before expiration.

# 118. Certificate Chains

A server must present a proper chain up to an authority recognized by the client.

With Let's Encrypt, Certbot typically configures:

```text
fullchain.pem
privkey.pem
```

`fullchain.pem` contains the server certificate and necessary intermediates.

An incomplete chain may work on some systems that already have an intermediate cached, but fail elsewhere.

# 119. Private Key and Permissions

Never:

```bash
chmod 644 /etc/ssl/private/example.key
```

just to bypass an error.

Identify which process needs to read the key and use the strategy provided by the distribution/ACME.

Do not copy the private key to `/var/www`.

# 120. Log Rotation and Graceful Reload

When a log file is renamed by `logrotate`, Apache must reopen its files.

Distribution packages normally include this operation.

Do not create a parallel cron that:

```text
mv access.log access.old
```

without signaling Apache, risking to keep the descriptor of the old file.

# 121. Load Testing

Possible tools:

- `ab` for simple historical tests;
- `wrk`;
- `hey`;
- `k6`;
- specialized application tools.

Do not run aggressive benchmarks against a production system without authorization.

Measure at minimum:

```text
débit
p50/p95/p99
5xx
CPU
RAM
workers
backend
DB
```

# 122. Benchmark: Don't Confuse Throughput and Quality

A server that responds:

```text
100 000 req/s
```

to a 20-byte file does not predict the capacity of a real application.

Test representative scenarios:

- TLS;
- static files;
- API;
- hot/cold cache;
- slow backend;
- uploads;
- realistic concurrency.

# 123. Reverse Proxy Cache

`mod_cache` allows Apache to cache responses.

However, caching an authenticated application can expose data if the cache key does not correctly distinguish users or variants.

Before enabling:

- understand `Cache-Control`;
- `Vary`;
- cookies;
- authentication;
- invalidation;
- private/public content.

For complex cases, a CDN or dedicated cache may be easier to manage.

# 124. `Cache-Control`

Typical response for a versioned public resource:

```text
Cache-Control: public, max-age=31536000, immutable
```

For a private user page:

```text
Cache-Control: private, no-store
```

These values depend on application semantics. Apache cannot correctly guess if a response contains personal data.

# 125. Reverse Proxy and Streaming

For SSE, downloads, or streaming responses, verify:

- buffering;
- timeouts;
- compression;
- backend behavior;
- intermediate proxy;
- load balancer idle timeout.

A long request is not necessarily "slow" in the sense of a failure: it can be an intentional stream.

# 126. Large Uploads

Limit chain:

```text
navigateur
 ↓
CDN/LB
 ↓
Apache
 ↓
framework
 ↓
serveur applicatif
 ↓
stockage
```

Evaluate:

- body limit;
- duration;
- temporary space;
- quotas;
- antivirus if needed;
- MIME type/extension;
- filename;
- storage outside `DocumentRoot`.

# 127. Files Uploaded by Users

Never assume that an extension:

```text
.jpg
```

guarantees that the content is a safe image.

For uploads:

- generate a server filename;
- store outside executable root;
- validate content;
- set response type;
- disable CGI/PHP execution;
- apply quotas;
- serve via a separate domain if the threat model requires it.

# 128. Separate Static Content and Application

Architecture:

```text
/srv/myapp/public/static/
```

can be served directly by Apache, while:

```text
/api/
```

is proxied to the application.

Example:

```apache
Alias /static/ /srv/myapp/static/

<Directory /srv/myapp/static>
    Require all granted
</Directory>

ProxyPass /api/ http://127.0.0.1:8000/api/
ProxyPassReverse /api/ http://127.0.0.1:8000/api/
```

# 129. Exclude a Path from Proxy

Depending on the configuration format, a static path must be excluded before a general proxy rule.

Always consult the `ProxyPass` documentation on order and matching, then test:

```bash
curl -I https://example.com/static/app.css
curl -I https://example.com/api/health
```

Proxy rules must remain readable: a forest of exceptions often indicates that the URL space needs to be rethought.

# 130. Versioning a Configuration with Tests

An infrastructure repository may contain:

```text
apache/
├── README.md
├── sites/
│   ├── example.com.conf
│   └── app.example.com.conf
├── conf/
│   └── hardening.conf
└── tests/
    ├── test-http.sh
    └── test-tls.sh
```

CI:

```text
lint
 ↓
construction image de test
 ↓
apache2ctl configtest
 ↓
start
 ↓
curl smoke tests
 ↓
tests TLS
```

# 131. Header Validation

A simple test:

```bash
curl -sSI https://example.com/
```

Verify:

```text
HTTP/2 200
content-type
cache-control
strict-transport-security
x-content-type-options
content-security-policy si applicable
```

Do not check headers like a compliance checklist without understanding what they protect.

# 132. TLS Scanning

Tools like SSL Labs can provide an external diagnostic for a public service.

However, they only see:

- the public endpoint;
- exposed protocols/ciphers;
- the certificate;
- some HTTP properties.

They do not prove that the application, backend, or operating system is secure.

# 133. Apache Configuration Scanning

The review should specifically look for:

```text
ancien contrôle d'accès Apache 2.2
Indexes involontaire
AllowOverride All inutile
ProxyRequests On
TLS obsolète
racine trop large
admin/status publics
secrets dans conf
modules inutiles
logs sensibles
```

An automated scanner helps, but understanding the architecture remains necessary.

# 134. Migration Apache 2.2 → 2.4: Authorization

Old:

```apache
Order allow,deny
Allow from all
```

Modern:

```apache
Require all granted
```

Old:

```apache
Order deny,allow
Deny from all
Allow from 192.0.2.0/24
```

Modern:

```apache
Require ip 192.0.2.0/24
```

Do not mix both models within the same block without understanding `mod_access_compat`.

# 135. Migration: TLS

Remove legacy directives that mention:

```text
SSLv2
SSLv3
RC4
EXPORT
LOW
```

Then rebuild the policy based on:

- Apache version;
- OpenSSL;
- distribution policy;
- browsers/clients;
- current security recommendations.

# 136. Migration: `mod_php` to PHP-FPM

Old model:

```text
Apache + mod_php + prefork
```

Modern common model:

```text
Apache event
   ↓ FastCGI
PHP-FPM
```

Plan:

1. Install FPM;
2. Enable `proxy_fcgi`;
3. Configure the socket/pool;
4. Test PHP;
5. Switch MPM if compatible;
6. Disable the old PHP module;
7. Measure memory and performance.

# 137. Migration: `.htaccess` to VirtualHost

If you control the server, gradually move:

```text
.htaccess
   ↓
bloc <Directory> dans site/conf
```

Advantages:

- Centralized validation;
- Less file searching;
- Clearer configuration permissions;
- Versionable configuration.

Keep `.htaccess` when configuration delegation is genuinely required.

# 138. Apache and systemd

Commands:

```bash
systemctl status apache2
systemctl start apache2
systemctl stop apache2
systemctl restart apache2
systemctl reload apache2
systemctl enable apache2
```

View the unit:

```bash
systemctl cat apache2
```

View the current boot journal:

```bash
journalctl -u apache2 -b --no-pager
```

See also [[Initialisation système et des services]].

# 139. Do Not Directly Modify the Package Unit

For a systemd override:

```bash
sudo systemctl edit apache2
```

This creates a drop-in under:

```text
/etc/systemd/system/apache2.service.d/
```

Avoid directly modifying files under:

```text
/lib/systemd/system/
```

or:

```text
/usr/lib/systemd/system/
```

as a package update may replace them.

# 140. systemd Resources

You can add service limits via a drop-in when justified.

Examples of directive families:

```text
LimitNOFILE=
MemoryMax=
TasksMax=
```

But applying a limit without understanding the load can create an artificial outage.

Measure and test under load before production.

# 141. Startup After Network

A reverse proxy to a local service does not need to guarantee that the backend is ready at the exact moment Apache starts: it can temporarily return 503/502.

For strict orchestration, coordinate systemd units or use readiness/health checks.

Do not add `After=network-online.target` dependencies to all services reflexively.

# 142. Backend DNS

With:

```apache
ProxyPass / http://backend.internal:8000/
```

backend DNS resolution and connection reuse behavior must be understood.

In environments where the backend address changes frequently, verify that the chosen Apache mechanism matches the expected service discovery.

For Kubernetes, the stable Service is typically used rather than a Pod IP.

# 143. IPv6

Listening:

```bash
sudo ss -ltnp | grep apache2
```

DNS:

```bash
dig A example.com
dig AAAA example.com
```

A site may work in IPv4 and fail in IPv6 if an AAAA record points to a misconfigured machine.

Explicitly test:

```bash
curl -4 -I https://example.com/
curl -6 -I https://example.com/
```

# 144. Dual Stack and Firewall

Opening 443 in IPv4 does not always mean IPv6 follows depending on the firewall used.

Verify:

```bash
sudo nft list ruleset
```

or the chosen firewall tool.

Do not publish an AAAA record before confirming routing, firewall, Apache, and certificate on IPv6.

# 145. DNS CAA

A CAA record can limit which authorities are allowed to issue a certificate for the domain.

Conceptual example:

```dns
example.com. CAA 0 issue "letsencrypt.org"
```

Before adding a strict CAA policy, inventory all authorities used by the organization, including CDN/cloud services.

# 146. Wildcard Certificates

A wildcard certificate:

```text
*.example.com
```

typically does not cover:

```text
example.com
```

nor:

```text
a.b.example.com
```

according to standard matching rules.

ACME wildcard certificates typically require DNS-01 validation.

# 147. TLS and Backend

If Apache terminates TLS and communicates with a local backend:

```text
client --TLS--> Apache --HTTP--> 127.0.0.1
```

the local segment is not encrypted, but it remains confined to the machine if the backend listens only on loopback.

Between machines:

```text
Apache -- réseau --> backend
```

evaluate internal TLS or a trusted network based on the threat model.

# 148. Backend TLS Verification

When the reverse proxy uses HTTPS to a backend, it's important to understand how Apache verifies the backend's certificate.

Never permanently disable verification just to make an incorrect certificate work.

Install the appropriate internal CA or use a certificate matching the backend's name.

# 149. `Host` Headers and Security

The client controls the `Host` header in its HTTP request.

An application should not use it without validation for:

- constructing sensitive links;
- generating password reset URLs;
- determining a tenant;
- calculating a trusted origin.

Apache selects the VirtualHost based on the name, but the application should also have its own list of allowed hosts if necessary.

# 150. Fallback VirtualHost

The first VirtualHost for an address/port receives requests where the `Host` does not match any other site.

To reduce unexpected behavior, a fallback site can be defined that serves no sensitive application.

Example:

```apache
<VirtualHost *:80>
    ServerName default.invalid
    <Location />
        Require all denied
    </Location>
</VirtualHost>
```

Adapt to local strategy and load order.

# 151. Do Not Trust `ServerName` as an Access Control

`ServerName` is primarily for VirtualHost routing/identity.

It is not an ACL.

To protect `/admin`, use:

```apache
Require ip ...
```

and/or authentication, a VPN, a firewall, etc.

# 152. Separate Public Frontend and Administration Interface

Preferred architecture:

```text
Internet → app.example.com
VPN      → admin.internal.example
```

rather than a fully public admin interface protected only by a hard-to-guess URL.

A layered defense can combine:

- VPN;
- source network;
- application-level MFA;
- strong authentication;
- logs/audit.

# 153. ACME Certificate Backup and Restoration

Depending on the ACME tool, the directory contains more than just a certificate:

- keys;
- ACME accounts;
- history;
- links;
- renewal settings.

Do not partially copy `/etc/letsencrypt/live` without understanding the links to `archive` and Certbot's structure.

Test restoration in an isolated machine.

# 154. System Clock and TLS

An incorrect system date can cause:

- certificates marked "not yet valid";
- certificates considered expired;
- logging issues;
- application token errors.

Check:

```bash
timedatectl
```

See the distribution's configured synchronization.

# 155. Global Server Name

Apache may warn if it doesn't know its global canonical name.

An appropriate global `ServerName` can be defined in a fragment under `conf-available` if needed.

Do not add:

```apache
ServerName localhost
```

without thinking simply to suppress a warning on a machine that must have a specific canonical name.

# 156. `apache2ctl -S` is Prioritized

When multiple sites exist, this command should become a reflex:

```bash
sudo apache2ctl -S
```

It provides better insight than:

```text
« j'ai modifié le bon fichier, pourquoi ça ne marche pas ? »
```

as it shows **what Apache has actually loaded**.

# 157. `apache2ctl -t -D DUMP_RUN_CFG`

According to the version, dump options allow inspecting certain computed parameters.

Example:

```bash
sudo apache2ctl -t -D DUMP_RUN_CFG
```

Also use:

```bash
sudo apache2ctl -t -D DUMP_VHOSTS
sudo apache2ctl -t -D DUMP_MODULES
```

or the equivalent available commands.

# 158. Conditional Configuration `<IfModule>`

Example:

```apache
<IfModule mod_headers.c>
    Header always set X-Content-Type-Options "nosniff"
</IfModule>
```

This avoids an error if the module is missing, but may also hide an important configuration that is never applied.

For a critical security requirement, it may be preferable to **explicitly fail the deployment** if the expected module is not loaded.

# 159. `<IfVersion>`

`mod_version` allows conditions based on Apache version.

Useful during temporary migrations, but a configuration that accumulates:

```text
si 2.2
si 2.4.20
si 2.4.50
```

becomes difficult to maintain.

Prefer a clearly defined supported version base.

# 160. Third-Party Modules

A third-party module runs within the Apache process and can therefore affect:

- stability;
- security;
- memory;
- compatibility during updates.

Before installation:

- check maintenance;
- distribution package;
- security policy;
- compatibility with 2.4;
- real need.

A reverse proxy to a separate service is sometimes safer than an unmaintained native module.

# 161. Do Not Compile Apache Without Reason

On a server distribution:

```bash
apt install apache2
```

is generally preferable to:

```text
./configure
make
make install
```

because the package provides:

- security updates;
- systemd unit;
- logrotate integration;
- configuration directory structure;
- dependencies;
- distribution conventions.

Compiling may be justified for a specific need, but creates additional maintenance responsibility.

# 162. Apache Is Not a Full WAF

Filtering modules exist, notably ModSecurity in some environments, but installing a WAF does not fix:

- SQL injection;
- XSS;
- application access control;
- exposed secrets;
- vulnerable dependencies.

A WAF is a complementary layer, with rules, false positives, updates, and monitoring.

# 163. Rate Limiting

Apache has various modules and mechanisms for limiting, but for sophisticated user/API policies, the application, an API gateway, CDN, or WAF is often better positioned.

Limiting solely based on IP can penalize:

- enterprise NAT;
- universities;
- mobile operators;
- shared proxies.

Design according to the actual identity available.

# 164. Defense Against Bots

The `User-Agent` is freely chosen by the client.

A rule:

```text
bloquer si User-Agent = badbot
```

is easily circumvented.

Abuse prevention combines:

- quotas;
- authentication;
- reputation;
- behavioral analysis;
- CDN/WAF;
- application limits.

# 165. Compression and Secrets

Response compression mixing secrets and controlled inputs can have cryptographic implications in certain historical/advanced scenarios.

Do not disable all compression reflexively, but avoid compressing sensitive responses when the threat model requires it and follow the application stack's recommendations.

# 166. Hop-by-Hop Headers

In a proxy chain, some headers have connection-specific scope and should not be transmitted as end-to-end headers.

Apache and its proxy modules handle protocol rules, but manual header configuration must respect this distinction.

Historical examples of hop-by-hop concepts:

```text
Connection
Upgrade
TE
```

Consult current HTTP RFCs for precise rules.

# 167. URL Canonicalization

Choose a canonical form:

```text
https://example.com/
```

rather than serving simultaneously without strategy:

```text
http://example.com
https://example.com
https://www.example.com
http://www.example.com
```

Redirect variants to the desired form.

This improves:

- consistency;
- cookies;
- SEO;
- caches;
- absolute links;
- observability.

# 168. `www` or Non-`www` Redirection

Example to the naked domain:

```apache
<VirtualHost *:80>
    ServerName www.example.com
    Redirect permanent / https://example.com/
</VirtualHost>
```

For HTTPS, the VirtualHost `www.example.com` must still have a valid certificate if the browser connects via HTTPS before receiving the redirect.

# 169. Redirects and 301/308 Codes

`301` has been historically very widely used.

`308 Permanent Redirect` explicitly preserves the method and body.

For an API `POST`, the semantics of redirection are important.

Do not choose a code solely out of habit; verify the desired client behavior.

# 170. `HEAD`

A `HEAD` request asks for the same metadata as `GET` without a response body.

Test:

```bash
curl -I https://example.com/
```

An application/proxy must correctly handle `HEAD`; blocking it can break checks, crawlers, or caches.

# 171. `OPTIONS`

`OPTIONS` can be used for:

- discovering capabilities;
- CORS preflight;
- WebDAV depending on context.

Do not arbitrarily block it if a cross-origin web API depends on it.

# 172. WebDAV

Apache provides DAV modules.

WebDAV potentially allows remote resource modification.

If not used:

- do not enable DAV modules/configurations;
- remove unnecessary endpoints.

Security patches 2.4.68 also include an issue affecting `mod_dav_fs`, illustrating the importance of reducing module surface area.

# 173. FTP Proxy

`mod_proxy_ftp` existed historically, but its usage is now specialized.

Version 2.4.68 also fixes several vulnerabilities in this module.

If FTP proxy is not used: do not enable it.

# 174. Module Inventory

Periodically create:

```bash
apache2ctl -M | sort
```

Then sort:

```text
nécessaire
compris
propriétaire/tiers
inutilisé
à supprimer
```

Each additional module is code loaded into or around the server.

# 175. Site Inventory

```bash
ls -1 /etc/apache2/sites-enabled/
```

For each site:

- owner;
- domain;
- destination;
- certificate;
- logs;
- backend;
- planned end date;
- criticality.

Forgotten VirtualHosts often become unmanaged attack surfaces.

# 176. Expired Domains

An old VirtualHost for a domain no longer controlled by the organization can become dangerous if the domain is repurchased or redirected elsewhere.

When decommissioning a service:

1. remove DNS;
2. remove certificate/ACME;
3. disable the VirtualHost;
4. remove backend;
5. clean up monitoring;
6. keep necessary archives;
7. document the end of life.

# 177. Temporary Sites

For a staging environment:

```text
staging.example.com
```

do not assume "no one knows the URL."

Protect with:

- VPN;
- IP allowlist;
- authentication;
- test identity;
- exclude real sensitive data.

# 178. Robots and Staging

`robots.txt` is not a security mechanism.

It indicates a preference to cooperative crawlers.

A staging site containing confidential data must be inaccessible to unauthorized users, not just marked as such:

```text
Disallow: /
```

# 179. Secrets in URLs

Avoid:

```text
https://example.com/download?api_key=SECRET
```

A URL may appear in:

- Apache logs;
- proxy;
- analytics;
- browser history;
- referer depending on policy;
- screenshots;
- monitoring.

Prefer appropriate authentication mechanisms.

# 180. Log Redaction

If an existing application places secrets in query strings, a temporary strategy may aim to avoid logging the full query.

But the proper fix involves modifying the application protocol.

Do not invent fragile masking regexes as the sole protection.

# 181. Static Files with Hash

Frontend pipeline:

```text
main.js
  ↓ build
main.6c98d2.js
```

Then:

```text
Cache-Control: public, max-age=31536000, immutable
```

The HTML references the new name at every deployment.

This greatly simplifies browser/CDN caching.

# 182. `sendfile`

Apache can leverage kernel mechanisms to efficiently serve files.

On certain network filesystems or specific configurations, directives like `EnableSendfile` may influence behavior.

Do not modify values solely based on a local benchmark: verify actual storage (NFS, overlay, VM, container).

# 183. NFS and web files

With NFS:

- latency;
- consistency;
- locks;
- attributes;
- `sendfile`;
- network unavailability

can change the behavior of a static server.

An object storage + CDN may be more suitable for large sets of immutable assets.

# 184. Reverse proxy to containers

Avoid proxying to a hardcoded ephemeral container IP:

```apache
ProxyPass / http://172.18.0.5:8000/
```

Prefer a stable name/service provided by the orchestrator or publish the backend on a stable socket/port managed by the host.

# 185. Docker Compose

Possible architecture:

```text
Apache hôte
  ↓ 127.0.0.1:18000
Docker publish
  ↓
app:8000
```

Publish the backend only on loopback:

```text
127.0.0.1:18000:8000
```

rather than on all interfaces if only Apache needs to access it.

See [[Docker]].

# 186. Backend and health checks

An `/health` endpoint must be:

- fast;
- non-destructive;
- minimally dependent on non-essential elements;
- sufficiently representative of availability.

Do not do:

```text
/health → exécute une migration SQL
```

or a costly operation every second.

# 187. Draining during deployment

With multiple backends:

```text
BalancerMember A
BalancerMember B
```

a proper deployment can:

1. remove A from traffic;
2. wait for ongoing requests;
3. update A;
4. check readiness;
5. put A back;
6. repeat for B.

This avoids a global outage.

# 188. Sessions and load balancing

If the application stores sessions in local memory, load balancing may require affinity ("sticky session").

A more robust architecture often stores sessions in:

- database;
- Redis;
- signed token according to design;
- other shared storage.

This facilitates backend replacement.

# 189. TLS termination and client IP

When an external load balancer terminates TLS, Apache may sometimes see:

```text
source = load balancer
proto = HTTP
```

It is then necessary to securely transmit:

```text
client IP
proto public
host public
```

and configure trust in the load balancer.

# 190. PROXY protocol

Some load balancers transmit the client address via the PROXY protocol at the connection level rather than via an HTTP header.

Support depends on modules/version and architecture.

Do not send PROXY protocol to a port not configured to understand it: the first line of the connection would be interpreted as invalid HTTP/TLS.

# 191. TLS passthrough

Two models:

```text
TLS termination:
client --TLS--> LB --HTTP/TLS--> Apache
```

```text
TLS passthrough:
client --TLS------------------> Apache
       LB ne déchiffre pas
```

Consequences differ for:

- certificates;
- SNI;
- WAF inspection;
- client IP;
- HTTP routing.

# 192. Apache as single frontend or intermediate component

Do not overlay:

```text
Caddy → Nginx → Apache → HAProxy → app
```

without clear necessity.

Each layer adds:

- configuration;
- timeout;
- logs;
- headers;
- certificates;
- failure points.

Document each proxy's responsibility.

# 193. Minimal architecture diagram

```text
              ┌──────────────┐
Internet ────▶│ Apache :443  │
              └──────┬───────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   /static/       /api/        /admin/
   fichiers      backend       backend
                :8000          :9000
```

The diagram must show:

- TLS termination;
- networks;
- ports;
- backends;
- trust boundaries.

# 194. Documentation of a VirtualHost

For each site, document:

```text
Nom public:
Propriétaire:
DNS:
Adresse(s):
Certificat/ACME:
DocumentRoot ou backend:
Compte backend:
Logs:
Monitoring:
Sauvegarde:
Date de revue:
```

This greatly reduces maintenance cost after several years.

# 195. Complete example: HTTPS static site

File:

```text
/etc/apache2/sites-available/example.com.conf
```

```apache
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com
    Redirect permanent / https://example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName example.com
    ServerAlias www.example.com

    DocumentRoot /srv/www/example.com/public

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/example.com/privkey.pem

    Protocols h2 http/1.1

    <Directory /srv/www/example.com/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    Header always set X-Content-Type-Options "nosniff"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    Header always set Strict-Transport-Security "max-age=86400"

    ErrorLog ${APACHE_LOG_DIR}/example.com-error.log
    CustomLog ${APACHE_LOG_DIR}/example.com-access.log combined
</VirtualHost>
```

The intentionally short HSTS `max-age` in this example allows for a cautious initial deployment. Increase after validating the HTTPS strategy.

# 196. Activate the full site

Modules:

```bash
sudo a2enmod ssl http2 headers
```

Site:

```bash
sudo a2ensite example.com.conf
```

Validation:

```bash
sudo apache2ctl configtest
sudo apache2ctl -S
```

Reload:

```bash
sudo systemctl reload apache2
```

Tests:

```bash
curl -I http://example.com/
curl -I --http2 https://example.com/
```

# 197. Complete example: HTTPS reverse proxy

```apache
<VirtualHost *:80>
    ServerName app.example.com
    Redirect permanent / https://app.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName app.example.com

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/app.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/app.example.com/privkey.pem

    Protocols h2 http/1.1

    ProxyRequests Off
    ProxyPreserveHost On

    RequestHeader set X-Forwarded-Proto "https"

    ProxyPass        / http://127.0.0.1:8000/ timeout=30
    ProxyPassReverse / http://127.0.0.1:8000/

    Header always set X-Content-Type-Options "nosniff"

    ErrorLog ${APACHE_LOG_DIR}/app.example.com-error.log
    CustomLog ${APACHE_LOG_DIR}/app.example.com-access.log combined
</VirtualHost>
```

Modules:

```bash
sudo a2enmod ssl http2 headers proxy proxy_http
```

# 198. Test the backend before Apache

Before:

```bash
curl -v http://127.0.0.1:8000/
```

Then locally with forced resolution:

```bash
curl --resolve app.example.com:443:127.0.0.1 \
  -v https://app.example.com/
```

Then from the external network.

This progression quickly isolates the failing layer.

# 199. Example: application under `/app/`

```apache
ProxyPass        /app/ http://127.0.0.1:8000/
ProxyPassReverse /app/ http://127.0.0.1:8000/
```

The application must be aware it may be mounted under a prefix like `/app/`.

Otherwise it may generate links:

```text
/static/app.css
```

instead of:

```text
/app/static/app.css
```

The issue then falls under the contract between proxy and application.

# 200. Example: Deny access to a directory

```apache
<Directory /srv/www/example.com/private>
    Require all denied
</Directory>
```

However, the best design often consists of not placing `private/` under a served tree.

# 201. Example: Local administration only

```apache
<Location /server-status>
    SetHandler server-status
    Require local
</Location>
```

Test from the machine:

```bash
curl http://127.0.0.1/server-status?auto
```

An SSH tunnel can allow remote inspection without directly exposing the route to the public network.

# 202. Example: IP + authentication

Require both:

```apache
<Location /admin>
    AuthType Basic
    AuthName "Admin"
    AuthUserFile /etc/apache2/htpasswd-admin

    <RequireAll>
        Require ip 192.0.2.0/24
        Require valid-user
    </RequireAll>
</Location>
```

The logical order is explicit thanks to `<RequireAll>`.

# 203. Example: IP or user

```apache
<RequireAny>
    Require ip 192.0.2.0/24
    Require valid-user
</RequireAny>
```

The choice of `AND`/`OR` must follow security needs; do not leave it implicit.

# 204. Lab 1 — Serve a static site

Objectives:

1. install Apache;
2. create `/srv/www/lab.example.test/public`;
3. create `index.html`;
4. create a VirtualHost on port 80;
5. add an entry to `/etc/hosts`;
6. enable the site;
7. run `configtest`;
8. reload;
9. test with `curl`;
10. examine the logs.

Constraints:

```text
Indexes désactivé
AllowOverride None
Require all granted
logs dédiés
```

# 205. Lab 1 — Validation

The result must pass:

```bash
apache2ctl configtest
apache2ctl -S
curl -f http://lab.example.test/
```

Then create a directory without `index.html`:

```text
/srv/www/lab.example.test/public/files/
```

Verify that access does **not** produce an automatic directory listing if `Indexes` is disabled.

# 206. Lab 2 — Reverse proxy

Launch a small lab backend:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Configure Apache:

```apache
ProxyRequests Off
ProxyPass /app/ http://127.0.0.1:8000/
ProxyPassReverse /app/ http://127.0.0.1:8000/
```

Enable:

```bash
sudo a2enmod proxy proxy_http
```

Then compare:

```bash
curl http://127.0.0.1:8000/
curl http://lab.example.test/app/
```

# 207. Lab 2 — Simulate a failure

Stop the backend.

Observe:

```bash
curl -v http://lab.example.test/app/
```

Then:

```bash
sudo tail -n 30 /var/log/apache2/lab-error.log
```

Identify the code produced by Apache and the corresponding error message.

Restart the backend and verify normal operation resumes.

# 208. Lab 3 — Lab HTTPS

For real Internet, use ACME.

For a closed lab, create a local CA or test certificate according to the chosen PKI course.

Configure:

```apache
SSLEngine on
SSLCertificateFile ...
SSLCertificateKeyFile ...
```

Then test:

```bash
openssl s_client -connect lab.example.test:443 -servername lab.example.test
```

and:

```bash
curl -vk https://lab.example.test/
```

`-k` is acceptable here only because local trust is not installed.

# 209. Lab 4 — HTTP/2

Enable:

```bash
sudo a2enmod http2
```

Configure:

```apache
Protocols h2 http/1.1
```

Verify:

```bash
curl -sv --http2 https://lab.example.test/ -o /dev/null
```

Compare the negotiated protocol before and after activation.

# 210. Lab 5 — Unix permissions and `403`

Voluntarily remove the traversal permission from a parent directory in a lab.

Observe the `403` and the log.

Diagnose with:

```bash
namei -l /srv/www/lab.example.test/public/index.html
```

Correct **the minimal necessary permission**.

Never use `chmod -R 777` in this lab.

# 211. Lab 6 — Misconfigured VirtualHost

Create two VirtualHosts on the same port.

Use:

```bash
apache2ctl -S
```

Then test:

```bash
curl -H 'Host: site-a.example.test' http://192.0.2.10/
curl -H 'Host: site-b.example.test' http://192.0.2.10/
```

Finally, test with an unknown name and identify the default VirtualHost.

# 212. Lab 7 — Observability

Enable `mod_status` locally.

Generate some requests:

```bash
for i in $(seq 1 50); do curl -s http://lab.example.test/ >/dev/null; done
```

Check:

```bash
curl http://127.0.0.1/server-status?auto
```

Identify metrics that would be useful for an alert.

# 213. Lab 8 — Latency logs

Create a `LogFormat` containing `%D`.

Perform:

```bash
curl http://lab.example.test/
```

Then:

```bash
tail -n 5 /var/log/apache2/lab-access.log
```

Compare a static resource to a proxy route intentionally made slower.

# 214. Lab 9 — Certificate and SNI

Configure two HTTPS VirtualHosts with two names.

Test:

```bash
openssl s_client -connect 192.0.2.10:443 -servername a.example.test </dev/null
```

Then:

```bash
openssl s_client -connect 192.0.2.10:443 -servername b.example.test </dev/null
```

Verify that the presented certificate changes as expected.

# 215. Lab 10 — Hardening

Starting from a deliberately bad configuration:

```apache
Options Indexes FollowSymLinks ExecCGI
AllowOverride All
ProxyRequests On
ServerSignature On
```

Identify each risk or maintenance cost.

Build the minimal version that only meets the functional need.

# 216. Checklist before production deployment

## System

- [ ] maintained distribution;
- [ ] security updates applied;
- [ ] time synchronized;
- [ ] firewall verified;
- [ ] backups defined;
- [ ] log storage monitored.

## Apache

- [ ] `apache2ctl configtest` passes;
- [ ] `apache2ctl -S` is understood;
- [ ] unused modules disabled;
- [ ] `ProxyRequests Off` unless explicit need for forward proxy;
- [ ] `Indexes` disabled unless required;
- [ ] `AllowOverride None` where possible;
- [ ] Apache 2.4 authorization using `Require`;
- [ ] MPM chosen consciously.

## TLS

- [ ] valid certificate for all names;
- [ ] private key protected;
- [ ] complete chain;
- [ ] automated renewal;
- [ ] expiration monitoring;
- [ ] obsolete protocols disabled;
- [ ] HSTS only after validation.

## Application / proxy

- [ ] backend not unnecessarily exposed;
- [ ] health check;
- [ ] consistent timeouts;
- [ ] proxy headers and trust documented;
- [ ] uploads outside executable zone;
- [ ] no secret data under `DocumentRoot`.

## Observability

- [ ] access/error logs;
- [ ] rotation;
- [ ] 5xx alerts;
- [ ] latency;
- [ ] worker saturation;
- [ ] backend availability;
- [ ] certificate;
- [ ] disk.

# 217. Common Errors

> [!danger] Error 1 — copying a 2010 TLS configuration
> Any presence of `SSLv2`, `SSLv3`, `RC4`, `EXPORT`, or `LOW` must trigger an immediate review.

> [!danger] Error 2 — using `Order allow,deny`
> Modern Apache 2.4 syntax is based on `Require`.

> [!danger] Error 3 — `chmod 777`
> This masks diagnostics and unnecessarily broadens permissions.

> [!danger] Error 4 — `ProxyRequests On`
> A reverse proxy does not require this.

> [!danger] Error 5 — `AllowOverride All` everywhere
> This delegates significant configuration and complicates reasoning.

> [!danger] Error 6 — leaving `Indexes` enabled
> A directory without an index may then become a publicly accessible file list.

> [!danger] Error 7 — placing `.env` under `DocumentRoot`
> Structural separation is more robust than adding a blocking rule afterward.

> [!danger] Error 8 — reloading without `configtest`
> A syntax error may render the service unavailable.

> [!danger] Error 9 — diagnosing only on the Apache side
> For a reverse proxy, test the backend directly.

> [!danger] Error 10 — treating Ubuntu version number as equivalent to upstream tracking
> Distributions backport fixes.

# 218. Diagnostic Method in 12 Commands

```bash
# 1. Service
systemctl status apache2 --no-pager

# 2. Journal
journalctl -u apache2 -n 100 --no-pager

# 3. Syntaxe
sudo apache2ctl configtest

# 4. VirtualHost
sudo apache2ctl -S

# 5. Modules
sudo apache2ctl -M

# 6. Écoute
sudo ss -ltnp | grep apache2

# 7. Test local HTTP
curl -v http://127.0.0.1/

# 8. Test nom forcé
curl --resolve example.com:443:127.0.0.1 -vk https://example.com/

# 9. DNS
dig example.com A AAAA

# 10. TLS
openssl s_client -connect example.com:443 -servername example.com </dev/null

# 11. Permissions
namei -l /srv/www/example.com/public/index.html

# 12. Backend
curl -v http://127.0.0.1:8000/
```

Adjust paths and ports to match the actual service.

# 219. Reference Commands

## Package

```bash
sudo apt install apache2
apt policy apache2
```

## Service

```bash
systemctl status apache2
sudo systemctl reload apache2
sudo systemctl restart apache2
```

## Validation

```bash
sudo apache2ctl configtest
sudo apache2ctl -S
sudo apache2ctl -M
sudo apache2ctl -V
```

## Sites

```bash
sudo a2ensite example.com.conf
sudo a2dissite example.com.conf
```

## Modules

```bash
sudo a2enmod ssl
sudo a2dismod autoindex
```

## Configurations

```bash
sudo a2enconf nom
sudo a2disconf nom
```

## Network

```bash
sudo ss -ltnp
curl -v http://127.0.0.1/
```

## Logs

```bash
journalctl -u apache2
sudo tail -f /var/log/apache2/error.log
```

# 220. Conceptual Summary

```text
Apache 2.4
│
├── écoute
│   └── Listen 80/443
│
├── routage
│   └── VirtualHost + ServerName
│
├── fichiers
│   └── DocumentRoot + Directory + Require
│
├── modules
│   ├── ssl
│   ├── http2
│   ├── proxy
│   ├── headers
│   └── ...
│
├── TLS
│   ├── certificat
│   ├── clé privée
│   ├── ACME
│   └── protocoles modernes
│
├── dynamique
│   ├── PHP-FPM
│   ├── WSGI
│   └── reverse proxy
│
├── exploitation
│   ├── configtest
│   ├── graceful reload
│   ├── logs
│   └── status/monitoring
│
└── sécurité
    ├── moindre privilège
    ├── modules minimaux
    ├── pas d'Indexes involontaire
    ├── pas d'open proxy
    ├── secrets hors DocumentRoot
    └── mises à jour
```

# 221. Official Sources

## Apache HTTP Server

- Apache HTTP Server 2.4 Documentation: https://httpd.apache.org/docs/2.4/
- Download and stable version: https://httpd.apache.org/download.cgi
- Apache HTTP Server 2.4 Vulnerabilities: https://httpd.apache.org/security/vulnerabilities_24.html
- Virtual Hosts: https://httpd.apache.org/docs/2.4/vhosts/
- Access Control: https://httpd.apache.org/docs/2.4/howto/access.html
- `mod_authz_core`: https://httpd.apache.org/docs/2.4/mod/mod_authz_core.html
- `mod_ssl`: https://httpd.apache.org/docs/2.4/mod/mod_ssl.html
- HTTP/2: https://httpd.apache.org/docs/2.4/howto/http2.html
- `mod_http2`: https://httpd.apache.org/docs/2.4/mod/mod_http2.html
- Reverse Proxy Guide: https://httpd.apache.org/docs/2.4/howto/reverse_proxy.html
- `mod_proxy`: https://httpd.apache.org/docs/2.4/mod/mod_proxy.html
- `mod_proxy_http2`: https://httpd.apache.org/docs/2.4/mod/mod_proxy_http2.html
- `mod_headers`: https://httpd.apache.org/docs/2.4/mod/mod_headers.html
- `mod_rewrite`: https://httpd.apache.org/docs/2.4/mod/mod_rewrite.html
- `mod_log_config`: https://httpd.apache.org/docs/2.4/mod/mod_log_config.html
- `mod_status`: https://httpd.apache.org/docs/2.4/mod/mod_status.html
- Security Tips: https://httpd.apache.org/docs/2.4/misc/security_tips.html

## Ubuntu / Debian

- Ubuntu Server — Apache2 installation: https://ubuntu.com/server/docs/how-to/web-services/install-apache2/
- Ubuntu Server — Apache2 configuration: https://documentation.ubuntu.com/server/how-to/web-services/configure-apache2-settings/
- Ubuntu Server — Apache2 modules: https://ubuntu.com/server/docs/how-to-use-apache2-modules/
- Ubuntu Server — TLS certificates / Certbot: https://ubuntu.com/server/docs/how-to/security/obtain-tls-certificates/
- Debian manpage `apache2ctl`: https://manpages.debian.org/apache2/apache2ctl.8
- Debian manpage `a2ensite`: https://manpages.debian.org/apache2/a2ensite.8

# 222. Key points

> [!summary]
> 1. Apache 2.4 is a **modular** HTTP server; understanding active modules is essential.
> 2. On Debian/Ubuntu, work with `sites-available`, `mods-available`, `a2ensite`, `a2enmod`, and `apache2ctl`.
> 3. Always run **`apache2ctl configtest`** before reloading.
> 4. `apache2ctl -S` is the primary tool for understanding VirtualHost selection.
> 5. In Apache 2.4, use **`Require`**, not the older `Order/Allow/Deny` directives from 2.2.
> 6. Never copy old TLS suites using SSLv2, RC4, EXPORT, or LOW.
> 7. For public certificates, automate with **ACME** when possible.
> 8. For a modern backend, Apache works very well as a **reverse proxy** or frontend for **PHP-FPM**.
> 9. `ProxyRequests On` is not necessary for reverse proxying and can create a dangerous open proxy.
> 10. The proper operational workflow is: **measure → modify → validate → graceful reload → test → observe**.
