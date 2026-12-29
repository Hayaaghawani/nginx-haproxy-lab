# Nginx: Web Server, Reverse Proxy and Load Balancer

## 1. What is Nginx?

Nginx (pronounced "engine-x") is a web server that can also act as a
reverse proxy, load balancer, and HTTP cache.

A web server receives HTTP requests from clients and returns responses.
Depending on the configuration, Nginx can: - Serve static files such as
HTML, CSS, JavaScript, and images. - Forward requests to an application
server such as Node.js. - Require users to authenticate before accessing
a site. - Block requests for sensitive paths or files. - Route requests
to different websites or applications using virtual hosts. - Distribute
requests across multiple backend servers.

Nginx is configured mainly through configuration files, commonly under
`/etc/nginx/`.

## 2. Using Nginx as a web server and reverse proxy

In this lab, Nginx runs on each machine in front of the Node.js
application.

The request flow on an individual machine is:

``` text
Client / upstream proxy
        |
        v
      Nginx
        |
        | (after authentication and request checks)
        v
    Node.js app
```

Nginx listens for HTTP requests and forwards application requests to the
local Node.js process.

Example directive:

``` nginx
location / {
    proxy_pass http://127.0.0.1:3000;
}
```

`proxy_pass` forwards requests matched by this location to the
application listening on port `3000`. The application does not need to
be exposed directly to external clients.

Useful proxy headers include:

``` nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

They pass the original host, client address, proxy chain, and original
request scheme to the application. The application must be configured to
trust proxy headers appropriately; these headers should not
automatically be trusted from arbitrary clients.

## 3. Protecting sensitive files and paths

A web server should not expose files that are not intended to be public.
Examples include `.env`, `.git`, `.htpasswd`, and other dotfiles.

A common Nginx rule is:

``` nginx
location ~ /\. {
    deny all;
    access_log off;
    log_not_found off;
}
```

Explanation: - `location ~` defines a case-sensitive regular-expression
location. - `/\.` matches a slash followed by a literal dot. -
`deny all` rejects matching requests. - `access_log off` disables access
logging for these requests. - `log_not_found off` avoids logging
missing-file messages for these matches.

This is a useful additional protection, not a replacement for correct
file permissions or keeping secrets outside the web root.

### Important exception: `.well-known`

Do not blindly block every path beginning with a dot if the site needs
resources under `/.well-known/`. For example, ACME certificate
validation may use `/.well-known/acme-challenge/`.

If required, add a more specific exception before the general dotfile
rule, and test the resulting location selection. The exact rule depends
on the certificate-validation method and site configuration.

## 4. Configuring Basic Authentication

Basic Authentication makes Nginx request a username and password before
allowing access to a protected location.

It is useful for development and staging sites, internal tools, or
temporary access restrictions. It is not a replacement for
application-level authorization.

### Step 1: Install the password utility

On Ubuntu:

``` bash
sudo apt update
sudo apt install apache2-utils
```

This package provides the `htpasswd` command, which creates and manages
password files.

### Step 2: Create a directory for the password file

For the local Nginx configuration in this lab:

``` bash
sudo mkdir -p /etc/nginx/auth
```

### Step 3: Create the first user

``` bash
sudo htpasswd -c /etc/nginx/auth/.htpasswd devuser
```

You will be prompted to enter and confirm a password.

-   `htpasswd` manages usernames and password hashes.
-   `-c` creates a new password file. Use it only when creating the file
    for the first time because it overwrites an existing file.
-   `/etc/nginx/auth/.htpasswd` is the password-file path.
-   `devuser` is the username being added.

To add another user later, omit `-c`:

``` bash
sudo htpasswd /etc/nginx/auth/.htpasswd anotheruser
```

### Step 4: Configure Nginx

Inside the relevant `server` block, or inside a particular `location` if
only part of the site should be protected:

``` nginx
auth_basic "Development Environment";
auth_basic_user_file /etc/nginx/auth/.htpasswd;
```

-   `auth_basic` enables Basic Authentication and sets the text shown in
    the browser's authentication prompt.
-   `auth_basic_user_file` tells Nginx where to find the
    username/password-hash file.

In this lab, the VM used its own password-file path:

``` nginx
auth_basic_user_file /etc/nginx/.htpasswd;
```

The password file must be readable by the Nginx worker process. Keep it
outside the public web root and restrict its filesystem permissions.

### Step 5: Test and reload

Check the configuration:

``` bash
sudo nginx -t
```

Reload Nginx:

``` bash
sudo systemctl reload nginx
```

Test without credentials:

``` bash
curl -i http://localhost/
```

A protected resource should return `401 Unauthorized` and include a
`WWW-Authenticate` header.

Test with credentials:

``` bash
curl -i -u devuser http://localhost/
```

Curl prompts for the password if it is not supplied in the command.
Avoid putting passwords directly in shell history.

**Security note:** Basic Authentication sends a Base64-encoded
credential value, not an encrypted password. Use it over HTTPS when
traffic crosses an untrusted network. In this lab, TLS is terminated at
HAProxy, so the HAProxy-to-Nginx hop is HTTP; that hop should be
confined to a trusted/private network or protected with TLS in a
production design.

## 5. Nginx sites: available and enabled

On Ubuntu, Nginx commonly uses:

``` text
/etc/nginx/
├── sites-available/
│   └── nodejs-mysql-crud
└── sites-enabled/
    └── nodejs-mysql-crud -> ../sites-available/nodejs-mysql-crud
```

-   `sites-available` stores site configuration files, whether enabled
    or not.
-   `sites-enabled` contains configurations included by the main Nginx
    configuration, usually through
    `include /etc/nginx/sites-enabled/*;`.
-   A symbolic link is commonly used to enable a site.

For example:

``` bash
sudo ln -s /etc/nginx/sites-available/nodejs-mysql-crud \
  /etc/nginx/sites-enabled/nodejs-mysql-crud
```

The file name does not itself define the website hostname. The
`server_name` directive does.

## 6. Nginx can also be a load balancer

Nginx can distribute requests across multiple backend servers using an
`upstream` group.

Simplified example:

``` nginx
http {
    upstream app_servers {
        least_conn;
        server 10.0.0.11:3000;
        server 10.0.0.12:3000;
    }

    server {
        listen 80;
        server_name example.test;

        location / {
            proxy_pass http://app_servers;
        }
    }
}
```

Here: - `upstream app_servers` defines a group of backend servers. -
`least_conn` selects the server with the fewest active connections. -
`server` entries identify the backend destinations. - `proxy_pass`
forwards requests to the upstream group.

Nginx Open Source supports methods such as round-robin (the default),
`least_conn`, and `ip_hash`. It also supports passive failure detection.
Some advanced active health-check features are available in Nginx Plus
rather than the open-source edition.

Nginx can therefore combine web serving, reverse proxying, TLS
termination, authentication, and load balancing. Whether to combine
these roles depends on operational requirements, not on a technical
inability to do so.

## 7. Architecture used in this lab

Although Nginx can be the load balancer, **we did not use it for load
balancing in this project**. We used HAProxy as the central entry point
and load balancer.

``` text
                    Browser
                       |
                    HTTPS
                       |
                       v
             HAProxy (local machine)
             TLS termination
             HTTP load balancing
                       |
             +---------+---------+
             |                   |
             v                   v
       Local Nginx           VM Nginx
       127.0.0.1:8083       192.168.217.129:80
             |                   |
             v                   v
       Local Node.js         VM Node.js
       127.0.0.1:3000       Docker-published :3000
```

Each backend Nginx is responsible for Basic Authentication, blocking
sensitive dotfile paths, and reverse proxying to its local Node.js
application. HAProxy handles the external entry point, TLS termination,
and distribution of requests.

The local backend port `8083` and the VM backend port `80` are the
destinations HAProxy uses in this lab. The VM's Node.js application is
published by Docker on port `3000`, and VM Nginx proxies to it locally.

## 8. Worth to remember

### 8.1 `server_name` and virtual hosts

Nginx can host multiple sites on the same machine and listening port. It
selects a server block based on the destination address/port and the
HTTP `Host` header.

Example:

``` nginx
server {
    listen 80;
    server_name app1.example.test;
}

server {
    listen 80;
    server_name app2.example.test;
}
```

A request for `app1.example.test` and a request for `app2.example.test`
can reach different server blocks even though both use port 80.

If no configured name matches, Nginx uses the default server for that
listening address and port. `default_server` can explicitly designate
it:

``` nginx
listen 80 default_server;
```

### 8.2 The `/etc/hosts` file

The operating system's hosts file provides local hostname-to-IP
mappings. It is useful for testing virtual hosts without setting up
public DNS.

Example:

``` text
127.0.0.1   app1.example.test
127.0.0.1   app2.example.test
192.168.217.129   vm-app.example.test
```

On Linux, edit it with:

``` bash
sudo nano /etc/hosts
```

The mapping tells the local machine which IP address to connect to for
each hostname. It does **not** configure Nginx virtual hosts, create DNS
records for other machines, or set Nginx server-block priority. Each
client that needs these local mappings must have an appropriate
hosts-file entry, or use DNS.

### 8.3 Enabled-file order is not a general routing mechanism

The `sites-enabled/*` include is normally expanded in lexical filename
order. If two enabled server blocks use the same exact `server_name` on
the same listening address and port, Nginx will generally warn about the
conflicting name and ignore the later duplicate. This is not a good way
to design routing.

Use: - Different `server_name` values for different hostnames. -
`location` blocks for path-based routing. - `upstream` groups for load
balancing multiple instances of a service. - An explicit
`default_server` for unmatched requests.

### 8.4 Be careful with microservices

A microservice architecture does not require one virtual host per
service.

For example, one hostname can route different paths to different
services:

``` nginx
location /api/users/ {
    proxy_pass http://users_service;
}

location /api/orders/ {
    proxy_pass http://orders_service;
}
```

The correct routing approach depends on the design: host-based routing,
path-based routing, or load balancing between instances of the same
service. Do not rely on configuration file names or duplicate server
names to distinguish microservices.

## 9. Useful commands

``` bash
# Validate Nginx configuration
sudo nginx -t

# Display the complete effective configuration
sudo nginx -T

# Reload after a valid configuration change
sudo systemctl reload nginx

# Check service status
sudo systemctl status nginx

# Inspect enabled site links
ls -l /etc/nginx/sites-enabled/
```

A reload applies valid configuration changes without requiring a full
machine reboot.
