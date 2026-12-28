# http-client

HTTP client over fetch(): get, post, get_json, post_json.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install http-client
htpl pm install http-client@0.1.1
```

## Usage

```html
<import src="gadgets/http-client/gadget.htpl" />
```

## API

- `get(url: string) -> object`
- `post_json(url: string, obj: object) -> object`
- `get_json(url: string)`
- `post(url: string, body: string, headers: object) -> object`

## Notes from the source

http-client 0.1.1 - thin wrapper over the fetch() builtin.
      Public API (all dates/URLs are plain strings):
        get(url) -> object {status, text, json, headers, ok}
          GET the URL. ok is true when 200 <= status < 300.
          headers maps lowercase response-header names to string
          values (fetch() §17.3).
        post_json(url, obj) -> object {status, text, json, headers, ok}
          POST obj as a JSON body (Content-Type: application/json).
        get_json(url) -> parsed JSON value
          GET the URL and return its parsed JSON body. Throws a
          catchable error when the body is not JSON (see below).
          Returns the parsed JSON value only - no headers field;
          use get when response headers are needed.
        post(url, body, headers) -> object {status, text, json, headers, ok}
          POST the string body with the given headers object, e.g.
          {'Content-Type': 'application/json'}.
      Behaviour change 2026-11-22 (limits-clearing): get / post /
      post_json results now include a headers field (fetch()
      returns {status, text, json, headers}); before this,
      response headers were not surfaced by the language.
      ERRORS: a transport failure (DNS, connection refused, 15 s
      timeout) throws the catchable error `fetch failed: <url>`.
      An HTTP error status (404, 500, ...) does NOT throw - get /
      post / post_json return the object with ok=false and the
      status, so callers must check ok or status themselves.
      Behaviour change 2026-11-23 (Phase 20): fetch() itself now
      returns ok (true for 2xx), so _wrap passes res.ok through
      instead of recomputing it from the status - same public API,
      same results.
      get_json throws `get_json: response is not JSON: <url>` when
      the body is not JSON (a body that is exactly JSON null is
      returned as null, not an error). A transport failure inside
      get_json throws `fetch failed: <url>` like the others.
      Ownership: every function takes its arguments once and never
      reuses a moved value; results are fresh objects.

## License

MITNC-1.0. See [LICENSE](LICENSE).
