---
lastmod: 2026-12-18
date: 2016-09-30
toc: true
aliases: ["/docs/backends/overview/"]
linktitle: The backend object
title: Backend Configuration
description: Explore the backend configuration options in KrakenD API Gateway, allowing you to connect and integrate with your microservices efficiently
weight: 20
notoc: true
menu:
  community_current:
    parent: "040 Routing and Forwarding"
---
The concept of `backend` refers to the origin servers providing the necessary data to populate your endpoints. A backend can be something like your HTTP-based API, a Lambda function, or a Kafka queue, for example.

A `backend` can be any server inside or outside your network if it is reachable by KrakenD. For instance, you can create endpoints fetching data from your internal servers and enrich them by adding third-party data from an external API like Github, Facebook, or other services. You can also return everything aggregated in a single glorified response.

A `backend` object is an array of all the services that an [`endpoint`](/docs/endpoints/) connects to. It defines the list of hostnames connected to and the URL to send or receive the data. If a backend has more than one `host`, then the array is the [egress load balancing list](/docs/throttling/load-balancing/#balancing-egress-traffic-to-upstream).

When a KrakenD endpoint is hit, the engine requests **all defined backends in parallel** (unless a [sequential proxy](/docs/endpoints/sequential-proxy/) is used) and the content [merged and aggregated](/docs/endpoints/response-manipulation/#aggregation-and-merging) (unless you just proxy using the [`no-op` encoding](/docs/endpoints/no-op/)). The returned content is parsed according to its `encoding` or in some cases its `extra_config` configuration.

{{< note title="Returned status codes and headers" type="info" >}}
Because KrakenD is not a reverse proxy, the status code and headers returned depends on factors like the type of encoding and the configuration you have chosen. See [Status Codes](/docs/endpoints/status-codes/) and (Returning the backend headers and errors)[/docs/backends/detailed-errors/] for more details.
{{< /note >}}



## Backend/Upstream configuration
Inside the `backend` array, you need to create an object for each upstream service used by its declaring endpoint. The combination of `host` + `url_pattern`set the full URL that KrakenD will use to fetch your upstream services. Most of the backends will require a simple configuration like:
```json
{
    "host": ["http://your-api"],
    "url_pattern": "/url"
}
```

The `url_pattern` accepts `{variables}` from the endpoint definition, and on {{< badge >}}Enterprise{{< /badge >}} you can also [inject headers](/docs/enterprise/endpoints/dynamic-routing/) with patterns like `/{input_headers.X-Tenant}/foo`. See [Parameters in the URL pattern](#parameters-in-the-url-pattern) for how KrakenD checks and escapes the injected values.


All the options relative to the **backend definition** are:

{{< schema data="backend.json" >}}

Other configuration options such as the ones for [data manipulation](/docs/backends/data-manipulation/) are available. You will find them in each specific feature section.

## Backend configuration example
In the example below, KrakenD offers an endpoint `/v1/products` that merges the content from two different services using the URLs `/products` and `/offers`. The marketing (`marketing.myapi.com`) and the products (`products-XX.myapi.com`) API requests are fired simultaneously. KrakenD will load-balance among the listed hosts (here or in your [service discovery](/docs/backends/service-discovery/)) to pick one of the three hosts.

```json
{
    "endpoints": [
        {
            "endpoint": "/v1/products",
            "method": "GET",
            "backend": [
                {
                    "url_pattern": "/products",
                    "host": [
                        "https://products-01.myapi.com:8000",
                        "https://products-02.myapi.com:8000",
                        "https://products-03.myapi.com:8000"
                    ]
                },
                {
                    "url_pattern": "/offers",
                    "host": [
                        "https://marketing.myapi.com:8000"
                    ]
                }
            ]
        }
    ]
}
```

## Parameters in the URL Pattern
The `url_pattern` accepts **parameters** in curly braces that KrakenD replaces with values of the request before calling the backend. The values come from the endpoint `{variables}`, the [JWT claims](/docs/authorization/jwt-validation/#passing-claims-to-the-backend-url) like `{JWT.sub}`, the responses of a [sequential proxy](/docs/endpoints/sequential-proxy/) like `{resp0_id}`, and on {{< badge >}}Enterprise{{< /badge >}} the headers and query strings of [dynamic routing](/docs/enterprise/endpoints/dynamic-routing/). A parameter can be part of the path or of the query string of the `url_pattern`.

{{< note title="Client controlled values can change the backend URL" type="warning" >}}
When the client can influence the value of a parameter (a header, a query string, a JWT claim the user can edit, or a field of a previous backend response), the value can alter the URL that the backend receives: a `?` adds query string parameters, a `#` cuts the rest of the `url_pattern`, and a `/` adds path segments. Set `escape_url_params` to `true` in these backends.
{{< /note >}}

### Rejection of Dot Segments in Parameters
KrakenD returns a `400 Bad Request` when a parameter injected in the path of the `url_pattern` contains a `.` or `..` segment, also percent-encoded (`%2e%2e`, `..%2Fadmin`). Without this check, a value like `../../admin` reaches paths outside the `url_pattern` on any backend that normalizes dot segments. The check is always on, with no option to disable it.

The check applies only to the parameters that the `url_pattern` uses, and only to the path:

- A segment is the text between two `/`. Values like `v1.2`, `a..b` or `file.txt` pass the check.
- A `;` and anything after it in a segment don't count, because servers like Tomcat remove them before resolving the dot segments. `..;` and `..;x=1` return a `400`.
- When a parameter shares a segment with a literal `.` of the `url_pattern`, KrakenD checks the final path too. For instance, `/compare/{a}..{b}` returns a `400` when `a` is `x/` and `b` is `/admin`, or when both are empty.
- When `escape_url_params` is off, a value injected in the host ({{< badge >}}Enterprise{{< /badge >}}) can add a path with a `/`, and that path gets the same check: `http://{input_headers.X-Host}/users` returns a `400` for `x/../admin`.
- Values in the query string pass as they are, so `/search?q={q}` accepts `..` as a search term.
- The router also returns a `400` for endpoint `{variables}` equal to `.` or `..`, like a request to `/users/../admin`.
- When `escape_url_params` is off, a value with an invalid percent-encoding, like `%2` or `%zz`, also returns a `400`, because the rest of the URL could complete it into a dot segment.

{{< note title="Relative paths in parameters return a 400" type="info" >}}
If you build a relative path on purpose, for instance with a Lua script or a previous backend response that sets a parameter to `../other`, the request now returns a `400`. Set the parameter to the final path instead.
{{< /note >}}

### Escaping the Parameters
The `escape_url_params` option escapes every value injected in the `url_pattern` according to its position, so the value can't alter the structure of the URL. You set it in the `proxy` namespace of the backend's `extra_config`. For instance:

```json
{
  "endpoint": "/profile",
  "extra_config": {
    "auth/validator": {
      "alg": "RS256",
      "jwk_url": "https://auth.example.com/.well-known/jwks.json"
    }
  },
  "backend": [
    {
      "host": ["https://users.example.com"],
      "url_pattern": "/users/{JWT.email}/profile",
      "extra_config": {
        "proxy": {
          "escape_url_params": true
        }
      }
    }
  ]
}
```

In this example, a token with the email claim `a?admin=1` produces a backend request to `/users/a%3Fadmin=1/profile`. Without the option, the backend receives `/users/a?admin=1/profile`, a different path with an extra `admin` query string parameter.

The escaping depends on where the parameter is:

| Position | Example | Result |
|---|---|---|
| Path | `/users/{id}` | Path escaping: `/`, `?`, `#`, `%` and spaces are encoded. `a/b` becomes `a%2Fb`. |
| Query string | `/search?q={q}` | Query string escaping: `&` and `=` are encoded too. `x&admin=1` becomes `x%26admin%3D1`. |
| Host ({{< badge >}}Enterprise{{< /badge >}}) | `http://{input_headers.X-Tenant}.example.com` | No escaping: only letters, digits, `.`, `-` and `_` are accepted. Anything else returns a `400`. |

The default value is `false`, and values are injected as they come. Keep in mind these effects when you enable it:

- Values that carry a `/` on purpose, like a parameter holding a full path, reach the backend escaped (`a%2Fb`).
- A value that is already percent-encoded is encoded again: `a%2Fb` becomes `a%252Fb`, so the backend receives the value exactly as KrakenD got it. With [`disable_path_decoding`](/docs/service-settings/router-options/#disable_path_decoding) on, the endpoint `{variables}` arrive encoded and are encoded again.

### Rejection of Backslash Dot Segments
Some backends treat a backslash as a path separator, like IIS and the ASP.NET applications behind it. For them, a value like `..\admin` (that KrakenD sends as `..%5Cadmin`) resolves to `../admin`, even though it passes the dot segment check. Set `reject_backslash_dot_segments` to `true` in the `proxy` namespace of these backends, so the check also splits the segments at `\` and `%5C`:

```json
{
  "host": ["https://legacy.example.com"],
  "url_pattern": "/users/{JWT.sub}/profile",
  "extra_config": {
    "proxy": {
      "reject_backslash_dot_segments": true
    }
  }
}
```

With this option, values like `..\admin`, `x\..` or `..%5Cadmin` return a `400`, with or without `escape_url_params`. Values like `a\b` or `v1..\x` pass. The default value is `false`, because a backslash is not a separator in a URL, and most backends treat it as a regular character.

## Connecting to HTTPS backends with self-signed certificates
When using **self-signed certificates** in your backends, you must add the certificates to the local CA, or at least add them while developing the `allow_insecure_connections` setting to `true`. Example:

```json
{
  "version": 4,
  "client_tls": {
        "allow_insecure_connections": true
  },
  "endpoints": []
}
```
