---
date: 2026-12-07
lastmod: 2026-12-07
toc: true
linktitle: Aggregate a media review summary
title: Aggregate a media review summary from two backends
description: Use target, allow and group to compose a stable JSON response from two backends and detect incomplete reviews.
weight: 45
menu:
  community_current:
    parent: "060 Request and Response Manipulation"
---

A review screen needs a clip's title and duration from a media service and the title and state of its review queue from a second service. Both services return a `title`. Group their responses under different keys, and allow only the fields that the review screen reads. That way, a field added to either backend stays out of the public response unless you add it to the gateway configuration.

This example uses a fixture like the metadata an importer can store after parsing public media it is authorised to use. The [EasyDown API documentation](https://easydown.org/docs/en/api) describes one source for that metadata. I maintain EasyDown. The fixture runs locally and makes no calls to the upstream API.

<!--more-->

## Start the fixture services

Save this file as `fixture.py`. It serves both test backends and returns a `503` for one review request so you can see what an incomplete response looks like.

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


class Fixture(BaseHTTPRequestHandler):
    def do_GET(self):
        backend, _, clip_id = self.path.lstrip("/").partition("/")
        if backend == "media" and clip_id:
            self.reply(200, {
                "data": {
                    "title": "Release teaser",
                    "duration_ms": 12000,
                    "internal_tag": "import-v2",
                },
                "source": "fixture",
            })
        elif backend == "review" and clip_id == "unavailable":
            self.reply(503, {"state": "offline"})
        elif backend == "review" and clip_id:
            self.reply(200, {
                "title": "Accessibility",
                "state": "pending",
                "priority": 5,
            })
        else:
            self.reply(404, {"error": "unknown fixture route"})

    def reply(self, status, body):
        encoded = json.dumps(body).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(encoded)))
        self.end_headers()
        self.wfile.write(encoded)


ThreadingHTTPServer(("0.0.0.0", 8090), Fixture).serve_forever()
```

## Configure the endpoint

Save this file as `krakend.json`. The media backend uses `target: "data"` to select the object inside the envelope. Its `allow` list is relative to that selected object, so it contains `title` and `duration_ms` without the `data.` prefix. The review response is already an object at the root, so it does not need a `target`. Each `group` gives the resulting object its own key.

```json
{
  "version": 4,
  "port": 8080,
  "timeout": "2s",
  "endpoints": [
    {
      "endpoint": "/review-summary/{id}",
      "output_encoding": "json",
      "backend": [
        {
          "host": ["http://fixture:8090"],
          "url_pattern": "/media/{id}",
          "encoding": "json",
          "target": "data",
          "allow": ["title", "duration_ms"],
          "group": "media"
        },
        {
          "host": ["http://fixture:8090"],
          "url_pattern": "/review/{id}",
          "encoding": "json",
          "allow": ["title", "state"],
          "group": "review"
        }
      ]
    }
  ]
}
```

Save the Compose file as `compose.yaml` alongside the fixture and configuration. The gateway binds to loopback and the fixture is reachable only from the Compose network.

```yaml
services:
  fixture:
    image: python:3.13-alpine
    command: ["python", "/fixture.py"]
    volumes:
      - ./fixture.py:/fixture.py:ro
  gateway:
    image: krakend:3.0.6
    command: ["run", "-c", "/etc/krakend/krakend.json"]
    volumes:
      - ./krakend.json:/etc/krakend/krakend.json:ro
    ports:
      - "127.0.0.1:8080:8080"
```

## Check a complete and an incomplete response

Run `docker compose up -d`, then request the normal summary.

```sh
curl -si http://127.0.0.1:8080/review-summary/teaser
```

The response includes `X-Krakend-Completed: true` and this JSON object. The title of the review queue and the title of the clip are both present under separate keys.

```json
{
  "media": {"title": "Release teaser", "duration_ms": 12000},
  "review": {"title": "Accessibility", "state": "pending"}
}
```

Now request the ID that makes the review backend unavailable.

```sh
curl -si http://127.0.0.1:8080/review-summary/unavailable
```

With this configuration, KrakenD still returns HTTP 200 with the available `media` group, and sets `X-Krakend-Completed: false`. The `review` group is absent. A client can render the clip metadata while showing that the review state is unavailable. Keep this case in your tests, since treating an absent review as `pending` would give callers an incorrect state.

Run `docker compose down` when you finish.
