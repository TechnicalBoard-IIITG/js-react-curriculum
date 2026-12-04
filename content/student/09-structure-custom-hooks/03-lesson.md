# 4. Configuration, Fallback Fixtures and Pure Utilities

Configuration describes where an app should connect and which public mode it uses. In Vite, variables with the VITE_ prefix can be included in browser code. Treat every client-side value as public. A private API credential belongs on a server. Keep a stable local fixture behind the same service interface so development and tests work without the real API.

## Syntax and worked example

A browser entry can read a public value with `import.meta.env.VITE_API_BASE`. Restart the Vite dev server after editing an env file. Use an example env file with dummy values for teammates. The executable module below takes the same setting as a parameter so Node can test policy without Vite.

```text
VITE_API_BASE=https://api.example.com
```

```js run file="example.mjs"
function feedUrl(publicBase, page) {
  if (!publicBase) return null;
  const url = new URL("/events", publicBase);
  url.searchParams.set("page", String(page));
  return url;
}
async function getEvents({ publicBase, page, request }) {
  const url = feedUrl(publicBase, page);
  if (!url) return [{ id: "sample", title: "Practice session" }];
  const response = await request(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const rows = await response.json();
  if (!Array.isArray(rows)) throw new TypeError("Expected event rows");
  return rows;
}
const fixtureRequest = async url => ({
  ok: true,
  json: async () => [{ id: "live", title: `Page ${url.searchParams.get("page")}` }],
});
console.log((await getEvents({ page: 2 })).map(row => row.title).join(","));
const args = { publicBase: "https://api.example.com", page: 2 };
console.log((await getEvents({ ...args, request: fixtureRequest }))[0].title);
try {
  await getEvents({ ...args, request: async () => ({ ok: false, status: 503 }) });
} catch (error) {
  console.log(error.message);
}
```

```output
Practice session
Page 2
HTTP 503
```

## Walk through the example

- feedUrl returns null when no endpoint is configured. Otherwise it resolves a root path against a base and encodes the page query.
- getEvents uses a local fixture for null, checks any supplied request's status, parses JSON and validates the top-level structure.
- A fake request returns deterministic results based on the URL. The final call fakes 503 so the caller can recover visibly.

## Function deep dives

- `new URL(path, base)` returns a URL object or throws for invalid inputs. A leading slash discards the base path suffix. Keep the endpoint convention explicit.
- `getEvents({ publicBase, page, request })` accepts configuration, page number and a request implementation. It returns a promise for rows or rejects. In the real browser pass fetch as request and handle network failure in the owning hook.
- `Array.isArray(value)` returns a Boolean, which checks the container type. Validate each row as well when its fields are untrusted.

## Execution trace

| Step | Input or action | Result |
| --- | --- | --- |
| No endpoint | feedUrl returns null | Practice session |
| Endpoint and fake success | Page query is 2 | Page 2 |
| Fake HTTP failure | ok false, status 503 | HTTP 503 |

## Common mistakes in configuration and data

```js bad
const url = publicBase + "events?page=" + page;
const external = import.meta.env.VITE_API_SECRET;
const rows = await response.json();
```

| Incorrect code or approach | Why and symptom | Diagnosis and correction |
| --- | --- | --- |
| Join endpoint strings manually | The separator or base path can be wrong. | Print the URL. Use the URL and URLSearchParams APIs. |
| Put a secret in a VITE_ variable | It can ship to every browser. | Inspect the build and move the credential to server-side configuration. |
| Trust every parsed body as rows | A JSON error object can reach the view and break rendering. | Check HTTP success, then validate the body and show failure intentionally. |
