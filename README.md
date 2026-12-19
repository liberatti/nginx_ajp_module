# nginx_ajp_module

AJP13 protocol proxy module for NGINX, allowing NGINX to communicate directly with servlet containers such as Apache Tomcat, JBoss/WildFly, and GlassFish over AJP.

[Compatibility](#compatibility) •
[Installation](#installation) •
[Usage Examples](#usage-examples) •
[Directives](#directives) •
[Changelog](#changelog) •
[Authors](#authors) •
[License](#license)

---

## Compatibility

### NGINX & Platform Matrix

| Component | Version / Mode | Status | Notes |
|:----------|:---------------|:-------|:------|
| **NGINX** | `1.24.x`, `1.26.x`, `1.28.x` (Stable) | Supported | Last 3 NGINX stable/LTS branches; includes `ngx_table_elt_t` zeroing (`h->next = NULL`) for linked-list multi-value response headers (`Set-Cookie`, `Cache-Control`, `Link`). |
| **NGINX** | `1.29.x – 1.31.x` (Mainline) | Supported | Tested with `1.31.9` / OpenSSL 3. |
| **Build Mode** | Static (`--add-module`) | Supported | Links directly into the `nginx` binary. |
| **Build Mode** | Dynamic (`--add-dynamic-module`) | Supported | Builds `ngx_http_ajp_module.so` loaded via `load_module`. |
| **OpenSSL** | `1.1.1` / `3.x` | Supported | Safely forwards `SC_A_SSL_CERT`, `SC_A_SSL_CIPHER`, `SC_A_SSL_SESSION`, and `SC_A_SSL_KEY_SIZE` when running over HTTPS/mTLS. |
| **AJP13 Backends** | Tomcat `7 / 8.5 / 9 / 10 / 11`, JBoss / WildFly, GlassFish | Supported | Supports `secretRequired="true"` via `ajp_secret` or the optional second argument of `ajp_pass`. |
| **HTTP Methods** | Standard AJP13 methods + `PATCH` & custom methods | Supported | Built-in methods encoded directly; extended methods sent via `SC_M_JK_STORED` (`0xFF`) + `SC_A_STORED_METHOD` (`13`). |

---

## Installation

Grab the NGINX source code from [nginx.org](https://nginx.org/) (for example `1.31.9`) and compile this module either statically or dynamically.

### Static Module

```bash
wget 'https://nginx.org/download/nginx-1.31.9.tar.gz'
tar -xzvf nginx-1.31.9.tar.gz
cd nginx-1.31.9/
./configure --add-module=/path/to/nginx_ajp_module
make
make install
```

### Dynamic Module

```bash
wget 'https://nginx.org/download/nginx-1.31.9.tar.gz'
tar -xzvf nginx-1.31.9.tar.gz
cd nginx-1.31.9/
./configure --add-dynamic-module=/path/to/nginx_ajp_module
make modules
```

Load the compiled module at the top level of `nginx.conf`:

```nginx
load_module modules/ngx_http_ajp_module.so;
```

---

## Usage Examples

### Basic AJP Proxy with Keep-Alive

```nginx
http {
    upstream tomcats {
        server 127.0.0.1:8009;
        keepalive 16;
    }

    server {
        listen 80;

        location / {
            ajp_keep_conn on;
            ajp_pass tomcats;
        }
    }
}
```

### Authenticated AJP Connector (`ajp_secret`)

Apache Tomcat 8.5.51+, 9.0.31+, 10+, and 11+ default to `secretRequired="true"`. Configure a matching secret on both sides:

**Tomcat (`server.xml`):**

```xml
<Connector protocol="AJP/1.3"
           port="8009"
           address="127.0.0.1"
           secretRequired="true"
           secret="change-me-strong-secret" />
```

**NGINX:**

```nginx
location /app/ {
    ajp_keep_conn on;
    ajp_secret "change-me-strong-secret";
    ajp_pass tomcats;
}

# Equivalent two-argument shorthand:
location /app-short/ {
    ajp_keep_conn on;
    ajp_pass tomcats "change-me-strong-secret";
}
```

### Apache `mod_proxy_ajp` Migration (`retry=0,timeout=600`)

Equivalent to Apache's:

```apache
ProxyPass ajp://192.168.2.202:8009/app/servlet/certificado retry=0,timeout=600
```

```nginx
upstream app_ajp {
    server 192.168.2.202:8009 max_fails=0 fail_timeout=10s;
    keepalive 64;
}

server {
    listen 80;

    location /app/servlet/certificado {
        ajp_keep_conn on;
        ajp_connect_timeout 10s;
        ajp_read_timeout 600s;
        ajp_send_timeout 600s;
        ajp_next_upstream off;
        ajp_pass app_ajp;
    }
}
```

### HTTPS / mTLS Client Certificate Forwarding

When NGINX terminates TLS with client certificates, the module automatically forwards `SC_A_SSL_CERT`, `SC_A_SSL_CIPHER`, `SC_A_SSL_SESSION`, and `SC_A_SSL_KEY_SIZE` in the AJP13 request:

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;
    ssl_client_certificate /etc/nginx/certs/ca-chain.crt;
    ssl_verify_client   optional;
    ssl_verify_depth    5;

    location /app/servlet/certificado {
        if ($ssl_client_verify != SUCCESS) {
            return 403;
        }

        ajp_keep_conn on;
        ajp_pass app_ajp;
    }
}
```

### Response Caching

```nginx
http {
    ajp_cache_path /var/cache/nginx/ajp levels=1:2 keys_zone=ajp_cache:10m inactive=60m;

    server {
        listen 80;

        location /catalog/ {
            ajp_cache ajp_cache;
            ajp_cache_key "$scheme$host$request_uri";
            ajp_cache_valid 200 302 10m;
            ajp_cache_valid 404 1m;
            ajp_cache_use_stale error timeout invalid_header http_500 http_503 updating;
            ajp_cache_lock on;
            ajp_pass tomcats;
        }
    }
}
```

---

## Directives

### `ajp_buffer_size`

- **Syntax:** `ajp_buffer_size size;`
- **Default:** `ajp_buffer_size 4k|8k;` (one memory page)
- **Context:** `http`, `server`, `location`

Sets the size of the buffer used for reading the first part of the response received from the AJP server (which typically contains the response headers). By default it equals one buffer in `ajp_buffers`.

### `ajp_buffers`

- **Syntax:** `ajp_buffers number size;`
- **Default:** `ajp_buffers 8 4k|8k;`
- **Context:** `http`, `server`, `location`

Sets the number and size of buffers used for reading a response from the AJP server. At least `2` buffers are required. By default, one buffer equals one memory page (`4k`, `8k`, or `16k` depending on platform).

### `ajp_busy_buffers_size`

- **Syntax:** `ajp_busy_buffers_size size;`
- **Default:** `ajp_busy_buffers_size 8k|16k;` (`2 * buffer_size`)
- **Context:** `http`, `server`, `location`

Limits the total size of buffers that can be busy sending a response to the client while the response is not yet fully read. Must be at least `max(ajp_buffer_size, one ajp_buffer)` and less than `(num - 1) * size`.

### `ajp_cache`

- **Syntax:** `ajp_cache zone | off;`
- **Default:** `off`
- **Context:** `http`, `server`, `location`

Defines the shared memory zone used for caching responses. The zone must first be declared with `ajp_cache_path`. Incompatible with `ajp_store`.

### `ajp_cache_key`

- **Syntax:** `ajp_cache_key string;`
- **Default:** `none`
- **Context:** `http`, `server`, `location`

Defines the cache key expression. The hostname is not included by default, so include `$scheme$host` when serving multiple domains:

```nginx
ajp_cache_key "$scheme$host$request_uri$cookie_user";
```

### `ajp_cache_lock`

- **Syntax:** `ajp_cache_lock on | off;`
- **Default:** `ajp_cache_lock off;`
- **Context:** `http`, `server`, `location`

When enabled, only one request at a time is allowed to populate a new cache element matching the same `ajp_cache_key`; concurrent requests wait until the element appears in cache or the lock times out.

### `ajp_cache_lock_timeout`

- **Syntax:** `ajp_cache_lock_timeout time;`
- **Default:** `ajp_cache_lock_timeout 5s;`
- **Context:** `http`, `server`, `location`

Sets the timeout for `ajp_cache_lock`. When expired, the request is passed directly to the AJP server and the response is not cached.

### `ajp_cache_methods`

- **Syntax:** `ajp_cache_methods GET | HEAD | POST ...;`
- **Default:** `ajp_cache_methods GET HEAD;`
- **Context:** `http`, `server`, `location`

Defines HTTP methods whose responses will be cached. `GET` and `HEAD` are always included even when omitted:

```nginx
ajp_cache_methods POST;
```

### `ajp_cache_min_uses`

- **Syntax:** `ajp_cache_min_uses number;`
- **Default:** `ajp_cache_min_uses 1;`
- **Context:** `http`, `server`, `location`

Sets the number of requests after which a response will be cached.

### `ajp_cache_path`

- **Syntax:** `ajp_cache_path path [levels=levels] keys_zone=name:size [inactive=time] [max_size=size];`
- **Default:** `none`
- **Context:** `http`

Sets the path and parameters of a cache. Cached entries are stored as files named after the MD5 of the cache key:

```nginx
ajp_cache_path /data/nginx/cache levels=1:2 keys_zone=one:10m;
# Example path: /data/nginx/cache/c/29/b7f54b2df7773722d382f4809d65029c
```

### `ajp_cache_use_stale`

- **Syntax:** `ajp_cache_use_stale error | timeout | invalid_header | updating | http_500 | http_503 | http_404 | off ...;`
- **Default:** `ajp_cache_use_stale off;`
- **Context:** `http`, `server`, `location`

Determines when a stale cached response may be returned if an error occurs while communicating with the AJP server, or while the entry is being `updating`.

### `ajp_cache_valid`

- **Syntax:** `ajp_cache_valid [code ...] time;`
- **Default:** `none`
- **Context:** `http`, `server`, `location`

Sets caching duration per response status code. If only a duration is given, it applies to `200`, `301`, and `302`.

```nginx
ajp_cache_valid 200 302 10m;
ajp_cache_valid 301     1h;
ajp_cache_valid 404     1m;
ajp_cache_valid any     1m;
```

Response headers (`X-Accel-Expires`, `Expires`, `Cache-Control`) take precedence unless disabled with `ajp_ignore_headers`. Responses containing `Set-Cookie` are not cached by default.

### `ajp_connect_timeout`

- **Syntax:** `ajp_connect_timeout time;`
- **Default:** `ajp_connect_timeout 60s;`
- **Context:** `http`, `server`, `location`

Timeout for establishing a connection with the AJP upstream server. Cannot typically exceed `75s`. For slow response generation after connecting, use [`ajp_read_timeout`](#ajp_read_timeout).

### `ajp_header_packet_buffer_size`

- **Syntax:** `ajp_header_packet_buffer_size size;`
- **Default:** `ajp_header_packet_buffer_size 8k;`
- **Context:** `http`, `server`, `location`

Sets the buffer size of the AJP13 Forward Request packet. Clamped to a maximum of `64k` (`AJP_MAX_BUFFER_SZ`).

### `ajp_hide_header`

- **Syntax:** `ajp_hide_header field;`
- **Default:** `none`
- **Context:** `http`, `server`, `location`

By default, NGINX hides `Status` and `X-Accel-*` headers from the AJP server response. Use this directive to hide additional headers, or [`ajp_pass_header`](#ajp_pass_header) to explicitly expose hidden ones.

### `ajp_ignore_client_abort`

- **Syntax:** `ajp_ignore_client_abort on | off;`
- **Default:** `ajp_ignore_client_abort off;`
- **Context:** `http`, `server`, `location`

Determines whether closing a client connection aborts the in-flight request to the AJP server.

### `ajp_ignore_headers`

- **Syntax:** `ajp_ignore_headers field ...;`
- **Default:** `none`
- **Context:** `http`, `server`, `location`

Disables processing of selected response headers from the AJP server (`X-Accel-Redirect`, `X-Accel-Expires`, `X-Accel-Limit-Rate`, `X-Accel-Buffering`, `X-Accel-Charset`, `Expires`, `Cache-Control`, `Set-Cookie`, `Vary`).

### `ajp_intercept_errors`

- **Syntax:** `ajp_intercept_errors on | off;`
- **Default:** `ajp_intercept_errors off;`
- **Context:** `http`, `server`, `location`

Determines whether AJP responses with status codes `>= 300` are passed back to the client or intercepted by NGINX `error_page` directives.

### `ajp_keep_conn`

- **Syntax:** `ajp_keep_conn on | off;`
- **Default:** `ajp_keep_conn off;`
- **Context:** `http`, `server`, `location`

Enables persistent keep-alive connections to the AJP upstream pool (use together with `keepalive` inside the `upstream {}` block).

### `ajp_max_data_packet_size`

- **Syntax:** `ajp_max_data_packet_size size;`
- **Default:** `ajp_max_data_packet_size 8k;`
- **Context:** `http`, `server`, `location`

Sets the maximum size of an AJP13 request body data packet. Clamped to `[8k, 64k]`.

### `ajp_max_temp_file_size`

- **Syntax:** `ajp_max_temp_file_size size;`
- **Default:** `ajp_max_temp_file_size 1G;`
- **Context:** `http`, `server`, `location`

Limits the size of a temporary file when buffering large upstream responses to disk. Set to `0` to disable temporary files.

### `ajp_next_upstream`

- **Syntax:** `ajp_next_upstream error | timeout | invalid_header | http_500 | http_503 | http_404 | updating | off ...;`
- **Default:** `ajp_next_upstream error timeout;`
- **Context:** `http`, `server`, `location`

Specifies in which cases a request should be passed to the next server in the upstream group:

| Parameter | Description |
|:----------|:------------|
| `error` | An error occurred while establishing a connection, passing a request, or reading the response header. |
| `timeout` | A timeout occurred while connecting, passing a request, or reading the response header. |
| `invalid_header` | The server returned an empty or invalid response. |
| `http_500` | The server returned a `500` response. |
| `http_503` | The server returned a `503` response. |
| `http_404` | The server returned a `404` response. |
| `updating` | Accepted by bitmask parser for cache stale compatibility. |
| `off` | Disables passing a request to the next server (equivalent to Apache `retry=0` failover suppression). |

*(Note: `http_502` and `http_504` are not implemented in this module's bitmask.)*

### `ajp_pass`

- **Syntax:** `ajp_pass address [secret];`
- **Default:** `none`
- **Context:** `location`, `if in location`

Sets the address, upstream group, or Unix domain socket of the AJP server, with an optional AJP13 `secret` as the second argument:

```nginx
ajp_pass localhost:8009;
ajp_pass unix:/tmp/ajp.socket;
ajp_pass backend;
ajp_pass backend mysecret;
```

### `ajp_pass_header`

- **Syntax:** `ajp_pass_header field;`
- **Default:** `none`
- **Context:** `http`, `server`, `location`

Permits passing otherwise disabled header fields from the AJP server to the client.

### `ajp_pass_request_body`

- **Syntax:** `ajp_pass_request_body on | off;`
- **Default:** `ajp_pass_request_body on;`
- **Context:** `http`, `server`, `location`

Indicates whether the original request body is sent to the AJP server.

### `ajp_pass_request_headers`

- **Syntax:** `ajp_pass_request_headers on | off;`
- **Default:** `ajp_pass_request_headers on;`
- **Context:** `http`, `server`, `location`

Indicates whether the original request headers are sent to the AJP server.

### `ajp_read_timeout`

- **Syntax:** `ajp_read_timeout time;`
- **Default:** `ajp_read_timeout 60s;`
- **Context:** `http`, `server`, `location`

Sets the timeout for reading a response from the AJP server (measured between two successive read operations, not the entire response transfer).

### `ajp_secret`

- **Syntax:** `ajp_secret secret;`
- **Default:** `none`
- **Context:** `location`, `if in location`

Sets the secret sent in the AJP13 `SC_A_SECRET` attribute. May also be passed as the second argument to [`ajp_pass`](#ajp_pass).

### `ajp_send_lowat`

- **Syntax:** `ajp_send_lowat size;`
- **Default:** `ajp_send_lowat 0;`
- **Context:** `http`, `server`, `location`

Sets `SO_SNDLOWAT` on the upstream socket (supported on FreeBSD only; ignored with a warning on Linux).

### `ajp_send_timeout`

- **Syntax:** `ajp_send_timeout time;`
- **Default:** `ajp_send_timeout 60s;`
- **Context:** `http`, `server`, `location`

Sets the timeout for transmitting a request to the AJP server (measured between two successive write operations).

### `ajp_store`

- **Syntax:** `ajp_store on | off | string;`
- **Default:** `ajp_store off;`
- **Context:** `http`, `server`, `location`

Enables saving upstream responses to disk (mirror-on-demand, not a cache). Incompatible with `ajp_cache`:

```nginx
location /images/ {
    root       /data/www;
    error_page 404 = @fetch;
}

location @fetch {
    internal;
    ajp_pass         backend;
    ajp_store        on;
    ajp_store_access user:rw group:rw all:r;
    ajp_temp_path    /data/temp;
    root             /data/www;
}
```

### `ajp_store_access`

- **Syntax:** `ajp_store_access users:permissions ...;`
- **Default:** `ajp_store_access user:rw;`
- **Context:** `http`, `server`, `location`

Sets access permissions for newly created files and directories under `ajp_store`.

### `ajp_temp_file_write_size`

- **Syntax:** `ajp_temp_file_write_size size;`
- **Default:** `ajp_temp_file_write_size 8k|16k;` (`2 * buffer_size`)
- **Context:** `http`, `server`, `location`

Limits the size of data written to a temporary file at one time when buffering responses to `ajp_temp_path`.

### `ajp_temp_path`

- **Syntax:** `ajp_temp_path path [level1 [level2 [level3]]];`
- **Default:** `$NGX_PREFIX/ajp_temp`
- **Context:** `http`, `server`, `location`

Defines the directory for storing temporary files containing large responses received from the AJP server.

---

## Changelog

### v1.0.1

- **NGINX >= 1.23.0 fix:** Zero-initialize `ngx_table_elt_t` (`h->next = NULL`) after `ngx_list_push` in `ajp_unmarshal_response` to prevent SIGSEGV on multi-value response headers (`Set-Cookie`, `Cache-Control`, `Link`).
- **SSL helper safety (OpenSSL 3):** Initialize `ngx_str_t` outputs and guard `c->ssl != NULL`, `== NGX_OK`, and `data->data != NULL` in `sc_for_req_get_ssl_cert`, `sc_for_req_get_ssl_cipher`, `sc_for_req_get_ssl_session`, and `sc_for_req_get_ssl_key_size`.
- **Config memory safety:** Fix `ajp_max_data_packet_size` to use `ngx_conf_set_size_slot` instead of `ngx_conf_set_str_slot`.
- **Extended HTTP methods:** Support `PATCH` and other methods beyond `TRACE` using AJP13 `SC_M_JK_STORED` (`0xFF`) and `SC_A_STORED_METHOD` (`13`).
- **Header handling:** Stop mutating `r->headers_in` `Connection` header in-place inside `ajp_marshal_into_msgb`.
- **Bug fixes:** Fix off-by-one length in `sc_for_req_auth_type` and wrong array element returned in `sc_for_req_get_header_vaule_by_hash` (`Session-Route`).
- **Repository cleanup & LTS alignment:** Target the last 3 NGINX Stable/LTS branches (`1.24.x`, `1.26.x`, `1.28.x`) and mainline (`1.29.x – 1.31.x`); remove pre-1.7.9 `#if (nginx_version >= 1007009)` and `#ifdef NETWARE` legacy code, obsolete docs (`README.markdown`, `README.wiki`, `util/`), and unused test fixtures (`test/webapps/`, `test/inc/`, `test/README`).

### v1.0.0

- Remove deprecated `r->space_in_uri` usage for newer NGINX releases.
- Fix `-Wmaybe-uninitialized` warning in `ngx_http_ajp_msg.c`.
- Includes dynamic module support and `ajp_secret` / two-argument `ajp_pass upstream secret;`.

### v0.3

- Remove the `jvm_route` and `keepalive` module.

### v0.2

- Bug fixes.

### v0.1

- First release.

---

## Authors

- Weibin Yao (姚伟斌) — *yaoweibin AT gmail DOT com*
- Jinti Shen (路奇) — *jinti.shen AT gmail DOT com*
- Joshua Zhu (叔度) — *zhuzhaoyuan AT gmail DOT com*
- Simon Liu (雕梁) — *simohayha.bobo AT gmail DOT com*
- Matthew Ma (东坡) — *mj19821214 AT gmail DOT com*

## Acknowledgments

- Thanks to 李金虎 (*beagem@163.com*) for improving the keepalive feature with this module.

## License

This README template is derived from agentzh ([github.com/agentzh](https://github.com/agentzh)). Portions of the code are adapted from NGINX's FastCGI module (copyright Igor Sysoev) and Apache's `mod_proxy_ajp` design.

Licensed under the **BSD License**:

> Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:
>
> - Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
> - Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
