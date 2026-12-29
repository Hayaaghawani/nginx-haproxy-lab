# HAProxy: Load Balancing and SSL/TLS Termination

## 1. What is HAProxy?

HAProxy is a high-performance proxy that is commonly used for TCP and
HTTP load balancing.

It can sit in front of multiple servers, receive incoming connections,
choose an available backend, and forward traffic to it.

Common capabilities include: - HTTP and TCP load balancing. - Health
checks for backend servers. - Traffic distribution using different
algorithms. - Backend weights and server availability controls. -
Session persistence (sticky sessions). - TLS/SSL termination. - Request
routing and traffic inspection.

In this lab, HAProxy is the central entry point. It receives browser
traffic, redirects HTTP to HTTPS, terminates TLS, and distributes HTTP
requests between two Nginx backend servers.

## 2. Architecture used in this lab

``` text
                         Browser
                            |
                  http://localhost:80
                            |
                   HAProxy redirects
                      to HTTPS
                            |
                  https://localhost:443
                            |
                            v
                 HAProxy (local machine)
                 - TLS termination
                 - HTTP load balancing
                 - Backend health checks
                            |
                  Decrypted HTTP traffic
                     /             \
                    v               v
             Local Nginx         VM Nginx
             127.0.0.1:8083     192.168.217.129:80
                    |               |
                    v               v
             Local Node.js       VM Node.js
             127.0.0.1:3000     Docker-published :3000
```

Each Nginx backend handles Basic Authentication, blocks sensitive
dotfile paths, and proxies requests to the Node.js application running
on its own machine.

HAProxy does not need to know how the Node.js application is
implemented. Its job is to select and communicate with a backend.

## 3. HAProxy configuration structure

Main configuration file:

``` bash
/etc/haproxy/haproxy.cfg
```

HAProxy configuration is commonly divided into sections:

-   `global`: process-wide settings, logging, user/group, TLS defaults,
    and administrative socket.
-   `defaults`: settings inherited by frontend and backend sections,
    such as mode, logging, and timeouts.
-   `frontend`: defines how incoming connections are received.
-   `backend`: defines the destination servers and how traffic is
    distributed.
-   `listen`: combines frontend and backend behavior, often used for a
    statistics endpoint.

We retained the existing `global` and `defaults` sections in this lab.
The main architecture changes were made in the frontend and backend
sections.

## 4. Frontends: receiving traffic

### 4.1 HTTP frontend and HTTPS redirect

``` haproxy
frontend http_front
    bind *:80
    mode http
    http-request redirect scheme https code 301
```

Explanation: - `frontend http_front`: names the frontend. - `bind *:80`:
listens on port 80 on all available interfaces. - `mode http`: processes
traffic as HTTP. - `http-request redirect scheme https code 301`:
redirects the client to the HTTPS version of the requested URL.

This means HTTP is used to perform the redirect, not to serve the
application.

### 4.2 HTTPS frontend

``` haproxy
frontend https_front
    bind *:443 ssl crt /etc/haproxy/certs/localhost.pem
    mode http

    option forwardfor

    http-request set-header Host localhost
    http-request set-header X-Forwarded-Proto https

    default_backend nginx_servers
```

Explanation: - `bind *:443`: listens for HTTPS connections on port
443. - `ssl`: enables TLS on this listener. - `crt`: points to the PEM
bundle containing the certificate and private key. -
`option forwardfor`: adds an `X-Forwarded-For` header with the client's
address. - `set-header Host localhost`: sends the expected hostname to
the backend Nginx servers in this lab. -
`set-header X-Forwarded-Proto https`: tells the backend that the
original client used HTTPS. - `default_backend nginx_servers`: sends
requests to the backend group.

The `Host` header is deliberately fixed to `localhost` for this lab
because both backend Nginx configurations use `server_name localhost`.
In a multi-domain deployment, preserve or route the original Host header
appropriately instead of hardcoding one hostname.

## 5. Backends and load balancing

A backend defines the servers HAProxy can forward traffic to.

Our backend:

``` haproxy
backend nginx_servers
    mode http
    balance roundrobin

    server local 127.0.0.1:8083 check
    server vm 192.168.217.129:80 check
```

Explanation: - `backend nginx_servers`: defines a backend pool. -
`mode http`: uses HTTP-aware processing. - `balance roundrobin`: selects
servers in turn. - `server local ...`: defines the local Nginx
destination. - `server vm ...`: defines the VM Nginx destination. -
`check`: enables active TCP connection checks.

The ports are important: - Local Nginx listens on `127.0.0.1:8083`. - VM
Nginx listens on port `80` at `192.168.217.129`. - Each Nginx proxies to
its own local Node.js app on port `3000`.

HAProxy sends traffic to Nginx, not directly to the Node.js
applications.

## 6. Load-balancing algorithms

The algorithm controls how HAProxy chooses a backend for a new request
or connection. The appropriate choice depends on the workload and
whether the proxy is operating in HTTP or TCP mode.

### 6.1 Round-robin

``` haproxy
balance roundrobin
```

Distributes traffic sequentially across eligible servers.

Simplified example with two healthy servers:

``` text
Request 1 -> Local
Request 2 -> VM
Request 3 -> Local
Request 4 -> VM
```

It is simple and useful when servers have similar capacity and requests
have broadly similar costs.

It does not guarantee equal CPU usage, response time, or workload. A
request that takes a long time can make one server busier even if
request counts are evenly distributed.

### 6.2 Weighted round-robin

Weights influence how much traffic a server receives relative to other
servers.

``` haproxy
backend nginx_servers
    mode http
    balance roundrobin

    server local 127.0.0.1:8083 check weight 4
    server vm 192.168.217.129:80 check weight 1
```

With both servers healthy, the local server is given four times the
weight of the VM. Over enough scheduling decisions, the intended
distribution is approximately 4:1.

Weights are useful when servers have different CPU, memory, or capacity.
They do not mean that every exact group of five requests must be split
four-to-one.

### 6.3 Least connections

``` haproxy
balance leastconn
```

Chooses the eligible server with the fewest active connections, taking
server weights into account.

This can be useful when requests or sessions last for different amounts
of time. It is often more suitable than round-robin when some clients
hold connections open much longer than others.

### 6.4 Other algorithms

Other HAProxy algorithms include: - `balance source`: hashes the source
IP address to select a backend. The same source address will generally
map to the same server while the backend pool and configuration remain
stable. - `balance uri`: in HTTP mode, uses the request URI to select a
server. Requests for the same URI can map consistently to the same
server. - `balance hdr(name)`: uses a specified HTTP header value for
selection.

The exact algorithm should be selected based on the application and
traffic pattern. Hash-based selection is not a guarantee of session
persistence if the pool changes or the client source address changes.

## 7. Health checks

A load balancer should avoid sending requests to servers that are
unavailable.

### 7.1 TCP health checks

Our configuration uses:

``` haproxy
server local 127.0.0.1:8083 check
server vm 192.168.217.129:80 check
```

`check` tells HAProxy to periodically attempt a connection to the
configured server address and port.

If the connection fails, HAProxy can mark the server as down and stop
selecting it. When checks succeed again, the server can return to
service.

These checks establish whether the backend port accepts connections.
They do not prove that the Node.js application is healthy or that a
particular endpoint returns a correct response.

### 7.2 HTTP health checks

For an HTTP-aware application check, HAProxy can request a health
endpoint:

``` haproxy
backend nginx_servers
    mode http
    option httpchk GET /health
    http-check expect status 200

    server local 127.0.0.1:8083 check
    server vm 192.168.217.129:80 check
```

This checks that the backend responds to an HTTP request with the
expected status.

The `/health` endpoint must actually exist and return HTTP 200 on both
backends. If Basic Authentication protects it, configure a suitable
health-check exception or credentials deliberately; otherwise the check
may receive `401 Unauthorized` and mark a working backend unhealthy.

A useful health endpoint should test the component whose health matters.
A simple Nginx response only proves Nginx is responding; an
application-level endpoint can provide stronger evidence that the
application is functioning.

## 8. Sticky sessions (session persistence)

Normally, a load balancer can send successive requests from one client
to different backend servers.

That can cause problems if an application stores session state only in
local memory on one server. For example, a user might log in on the
local server, then have a later request sent to the VM, which does not
know that local session.

Sticky sessions attempt to keep a client associated with the same
backend.

### 8.1 Cookie-based persistence

In HTTP mode, HAProxy can insert a cookie identifying the selected
server:

``` haproxy
backend nginx_servers
    mode http
    balance roundrobin
    cookie SERVERID insert indirect nocache

    server local 127.0.0.1:8083 check cookie local
    server vm 192.168.217.129:80 check cookie vm
```

How it works: 1. HAProxy selects a backend for the initial request. 2.
HAProxy inserts a `SERVERID` cookie in the response. 3. The browser
stores the cookie. 4. On later requests, the browser sends the cookie
back. 5. HAProxy uses the cookie value to route the request to the
corresponding server.

`cookie SERVERID` names the persistence cookie. `insert` tells HAProxy
to insert it. `indirect` avoids forwarding the persistence cookie to the
backend as an ordinary application cookie. `nocache` adds cache-control
handling to avoid caching a response containing the inserted cookie.

Each `server` has a corresponding cookie value (`local` or `vm`).

### 8.2 Source-IP persistence

Another approach is:

``` haproxy
balance source
```

This hashes the client's source IP to select a backend. It can provide a
degree of persistence, but users behind the same NAT may share an IP,
and a user's IP may change. Backend pool changes can also alter
mappings.

### 8.3 Do we always need sticky sessions?

No. Prefer stateless application design or shared session storage where
practical. For example, sessions can be stored in Redis or another
shared data store so that any backend can handle a user's next request.

Sticky sessions are useful when an application genuinely depends on
server-local state, but they can make traffic distribution less flexible
and complicate failover.

## 9. SSL/TLS termination

### 9.1 What is SSL/TLS?

TLS (Transport Layer Security) encrypts communication between a client
and a server. "SSL" is still commonly used as a term, but modern HTTPS
uses TLS rather than obsolete SSL protocols.

When a browser accesses:

``` text
https://localhost
```

it establishes a TLS connection with the HTTPS endpoint. The server
presents a certificate that identifies the hostname and contains its
public key. The server proves possession of the corresponding private
key during the TLS handshake.

The certificate is public information. The private key must remain
secret.

### 9.2 What is TLS termination?

TLS termination means that HAProxy handles the browser's encrypted TLS
connection and decrypts the HTTP request.

After decryption, HAProxy can inspect HTTP information and forward the
request to a backend using ordinary HTTP.

``` text
Browser
   |
   | HTTPS: encrypted
   v
HAProxy
   |
   | TLS termination / decryption
   v
HTTP request
   |
   +------> Local Nginx
   |
   +------> VM Nginx
```

The response follows the reverse path. HAProxy encrypts the response
when sending it back over the browser's HTTPS connection.

In this lab, HAProxy-to-Nginx traffic is plain HTTP. This is suitable
only where that network hop is trusted and protected. In production, use
a private network with suitable controls or TLS between HAProxy and the
backends as required by the threat model.

### 9.3 Why terminate TLS at the load balancer?

If TLS is terminated at the load balancer: - The certificate and private
key can be managed centrally. - Backend Nginx servers do not each need a
separate public-facing TLS configuration. - Certificate renewal and TLS
policy can be managed at one entry point. - HAProxy can inspect HTTP
requests after decryption and apply HTTP-aware routing.

This is a common architecture, not a universal rule. Some environments
use end-to-end TLS or re-encrypt traffic from the load balancer to the
backend for additional protection.

## 10. Configuring TLS in HAProxy

### Step 1: Prepare the certificate and private key

HAProxy commonly uses a PEM file containing the certificate and private
key.

In this lab, we had a certificate and key available from the earlier
Nginx SSL exercise:

``` text
/etc/nginx/ssl/server.crt
/etc/nginx/ssl/server.key
```

Create a directory for HAProxy's certificate bundle:

``` bash
sudo mkdir -p /etc/haproxy/certs
```

Combine the certificate and private key:

``` bash
sudo sh -c 'cat /etc/nginx/ssl/server.crt /etc/nginx/ssl/server.key > /etc/haproxy/certs/localhost.pem'
```

The resulting PEM file contains the certificate followed by the private
key:

``` text
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----

-----BEGIN PRIVATE KEY-----
...
-----END PRIVATE KEY-----
```

The certificate and private key are still distinct cryptographic
objects; they are simply stored together in a file HAProxy can read.

If the certificate has intermediate certificates, include the required
certificate chain in the appropriate order as well.

### Step 2: Restrict access to the private key

``` bash
sudo chown root:haproxy /etc/haproxy/certs/localhost.pem
sudo chmod 640 /etc/haproxy/certs/localhost.pem
sudo chmod 750 /etc/haproxy/certs
```

Root owns the file, the HAProxy group can read it, and other users
cannot read it. HAProxy must be able to traverse the directory and read
the bundle.

### Step 3: Configure the HTTPS listener

``` haproxy
frontend https_front
    bind *:443 ssl crt /etc/haproxy/certs/localhost.pem
    mode http
    default_backend nginx_servers
```

-   `bind *:443` listens on port 443.
-   `ssl` enables TLS on the listener.
-   `crt` specifies the PEM bundle.
-   `default_backend` forwards accepted requests to the backend pool.

The existing `global` TLS defaults also apply to SSL-enabled bind
listeners unless overridden. In our original configuration these
included TLS 1.2 as the minimum version and configured cipher suites.

### Step 4: Redirect HTTP to HTTPS

``` haproxy
frontend http_front
    bind *:80
    mode http
    http-request redirect scheme https code 301
```

The browser is instructed to use HTTPS. The redirect itself is sent over
HTTP, so it does not encrypt the initial request; the subsequent HTTPS
request is encrypted.

### Step 5: Understand the HTTP backend hop

The HTTPS frontend decrypts traffic and forwards HTTP requests to the
Nginx backend servers:

``` haproxy
backend nginx_servers
    mode http
    balance roundrobin

    server local 127.0.0.1:8083 check
    server vm 192.168.217.129:80 check
```

There is no `ssl` option on these backend server lines, so HAProxy
connects to the Nginx servers over HTTP.

## 11. HAProxy statistics

Our configuration includes a local statistics endpoint:

``` haproxy
listen stats
    bind 127.0.0.1:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 5
```

It can be viewed locally at:

``` text
http://localhost:8404/stats
```

The page provides a visual overview of backend and server states,
connection counts, traffic, and other statistics.

The listener is bound to `127.0.0.1`, so it is accessible only from the
local machine unless access is deliberately changed. Do not expose an
administrative statistics endpoint publicly without appropriate access
controls.

## 12. Validate, reload, and test

### Validate the configuration

``` bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Do this before reloading. It checks the configuration syntax and reports
whether it is valid.

### Reload HAProxy

``` bash
sudo systemctl reload haproxy
```

### Check service status

``` bash
sudo systemctl status haproxy
```

### Inspect listening ports

``` bash
sudo ss -ltnp
```

Relevant listeners in this lab:

  Port       Service       Purpose
  ---------- ------------- ------------------------
  80         HAProxy       HTTP-to-HTTPS redirect
  443        HAProxy       HTTPS entry point
  8083       Local Nginx   Local backend
  80 on VM   VM Nginx      VM backend
  8404       HAProxy       Local statistics

### Test HTTP redirect

``` bash
curl -I http://localhost
```

Expect a `301` redirect to the HTTPS URL.

### Test HTTPS and Basic Authentication

``` bash
curl -k -i https://localhost/
```

Without credentials, the backend Nginx should return `401 Unauthorized`
if Basic Authentication is configured for the requested path.

With credentials:

``` bash
curl -k -i -u devuser https://localhost/
```

Curl prompts for the password. `-k` skips certificate verification and
is used here because the lab certificate is self-signed. It is for
testing only; it does not make the certificate trusted.

### Test load balancing

If the application exposes an endpoint that identifies which instance
handled the request, send repeated requests:

``` bash
for i in {1..10}; do
    curl -k -s -u devuser https://localhost/whoami
    echo
done
```

With both servers healthy and round-robin configured, responses should
show requests reaching both instances. Request distribution can be
affected by persistence, health state, and other configuration.

## 13. Worth to remember

-   **TLS termination is not the same as end-to-end encryption.** In
    this lab, the browser-to-HAProxy hop is HTTPS, while
    HAProxy-to-Nginx is HTTP.
-   **A TCP health check is not an application health check.** `check`
    proves that a connection can be established; an HTTP check can test
    a specific endpoint and expected status.
-   **Round-robin balances selections, not resource consumption.** A
    50/50 request split does not guarantee equal CPU use or response
    time.
-   **Weights express relative preference.** A weight of 4 compared with
    1 means the first server is assigned four times the relative weight,
    not that every exact five requests must split four-to-one.
-   **Sticky sessions are not always the best solution.** Shared session
    storage or stateless applications make backend replacement and
    scaling easier.
-   **The load balancer is a critical entry point.** Restrict direct
    access to backend ports where possible so clients cannot bypass
    HAProxy and its policies.
-   **A certificate must match the hostname.** The lab certificate
    includes `localhost` and `127.0.0.1`; it will not automatically be
    valid for an unrelated hostname.
-   **Keep private keys private.** Restrict file and directory
    permissions and plan certificate renewal.
-   **HAProxy and Nginx overlap.** Nginx can also perform TLS
    termination and load balancing. This lab uses HAProxy for those
    central responsibilities and Nginx on each backend for web-server
    and reverse-proxy responsibilities.
