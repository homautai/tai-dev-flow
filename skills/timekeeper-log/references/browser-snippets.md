# Browser snippets for timekeeper-log

Run each snippet **inside the logged-in page**, using the browser tool's JavaScript/evaluate action.
Snippets return JSON strings. Keep each call well under the tool's timeout (about 45s).
Never return or log tokens.

The response shapes of SRM and Timekeeper are not documented here. On the first run, inspect one page of
results (keys only) before relying on field names, and note what you found in `history.md`.

## SRM — leave requests and holidays (on `srm.url`)

```js
(async () => {
  const api = 'https://srm-api.siliconstack.com.au';           // srm.api
  const start = '2026-09-01', end = '2026-09-30';              // the period
  const firstPage = { 1: 1, 2: 1, 3: 1 };                      // per status; raise only to continue a truncated run
  const token = localStorage.getItem('accessToken');           // srm.tokenLocalStorageKey
  if (!token) return JSON.stringify({ error: 'NOT_LOGGED_IN' });
  const h = { Authorization: 'Bearer ' + token };
  const t0 = Date.now();
  const list = j => Array.isArray(j) ? j : (j.items || j.data || j.results || []);
  // Dates of an item: every ISO date value except created/updated/modified stamps.
  const days = x => Object.entries(x).filter(([k]) => !/^(created|updated|modified)/i.test(k))
    .map(([, v]) => typeof v === 'string' && /^\d{4}-\d{2}-\d{2}/.test(v) ? v.slice(0, 10) : null)
    .filter(Boolean).sort();
  const overlaps = d => d[0] <= end && d[d.length - 1] >= start;
  const requests = [], undated = [], truncated = [];
  const byStatus = async status => {                           // 1 pending, 2/3 approved/processed
    for (let page = firstPage[status]; page < 50; page++) {
      if (Date.now() - t0 > 35000) { truncated.push({ status, page }); return; }
      const r = await fetch(`${api}/srm/my-requests?page=${page}&pageSize=10&status=${status}&isAscSorting=false&Sort=updatedAt`, { headers: h });
      if (!r.ok) throw new Error(`HTTP ${r.status} (requests, status ${status}, page ${page})`);
      const items = list(await r.json());
      if (!items.length) return;
      for (const x of items) {
        const d = days(x);
        if (!d.length) undated.push({ status, ...x });         // no ISO date found: never drop it silently
        else if (overlaps(d)) requests.push({ status, ...x });
      }
    }
  };
  try {
    await Promise.all([1, 2, 3].map(byStatus));                // statuses in parallel, to stay under the timeout
    const hr = await fetch(`${api}/srm/common/holidays`, { headers: h });
    if (!hr.ok) throw new Error(`HTTP ${hr.status} (holidays)`);
    const hj = await hr.json(), hl = list(hj);
    const holidays = hl.length ? hl.filter(x => { const d = days(x); return !d.length || overlaps(d); }) : hj;
    return JSON.stringify({ requests, undated, holidays, truncated });
  } catch (e) {
    return JSON.stringify({ error: String(e.message || e) });
  }
})()
```
`pageSize` above 10 is capped by the server, so the snippet loops pages, the three statuses in parallel.
It filters to the period **inside the page**, so only requests whose dates overlap the period come back:
- The filter looks at every ISO date field except created/updated stamps, so it may keep a request that was only
  approved in the period. Check each one with the user (step 4); an extra row is harmless, a missing one is not.
- `undated`: items with no ISO date (another date format). Read their dates yourself; never drop them.
- `truncated` not empty: the 35s budget ran out. Run again with `firstPage` set to the pages listed there, and merge
  the results by id.
If the result is still too large, return only the fields you need: type, from/to dates, half-day flag, status.

## Timekeeper — totals for a period (on `timekeeper.url`)

```js
(async () => {
  const start = '2026-09-01', end = '2026-09-30';
  const userId = 'YOUR-TIMEKEEPER-USER-GUID';                  // timekeeper.userId
  const uri = `reports/single-column?filterExp=(startDate Eq \`${start}\`)and(endDate Eq \`${end}\`)and(lstUsers In \`${userId}\`)and(isBillable Eq \`2\`)and(isOvertime Eq \`2\`)and(typeChart Eq \`column-chart\`)and(groupBy In \`CustomerName\`)`;
  const r = await fetch('/data/get?uri=' + encodeURIComponent(uri), { credentials: 'include' });
  return JSON.stringify({ status: r.status, body: await r.text() });
})()
```
Timekeeper authenticates with the **session cookie** from the Microsoft login, so `credentials: 'include'`
from inside the Timekeeper tab is enough. A 401/403 means the session expired: ask the user to log in again.

## Timekeeper — lookup lists (on `timekeeper.url`)

Use these to check codes, or when the user asks for another customer, reporting code or activity.

```js
(async () => {
  const get = async u => {
    const r = await fetch('/data/get?uri=' + u, { credentials: 'include' });
    if (!r.ok) throw new Error('HTTP ' + r.status + ' (' + u + ')');
    return r.json();
  };
  try {
    const [activity, reporting, customer] = await Promise.all([get('activitycode'), get('reportingcode'), get('customer')]);
    return JSON.stringify({ activity, reporting, customer }).slice(0, 40000);
  } catch (e) { return JSON.stringify({ error: String(e.message || e) }); }
})()
```

## Timekeeper — post one chunk (on `timekeeper.url`)

Paste the content of `chunks/chunk-NN.json` as `entries`:

```js
(async () => {
  const entries = /* chunk-NN.json */ [];
  const ids = [];
  for (const e of entries) {
    const what = `${e.startDateTime || e.date} ${e.ticketNumber || ''} ${e.duration}h ${e.description}`;
    let r;
    try {
      r = await fetch('/data/post?uri=entry', {
        method: 'POST', credentials: 'include',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify(e)
      });
    } catch (err) { ids.push(`ERR network ${what}`); break; }
    if (!r.ok) { ids.push(`ERR ${r.status} ${what}`); break; }      // stop at the first error
    ids.push((await r.text()).trim());
  }
  const posted = ids.filter(x => !x.startsWith('ERR')).length;
  return JSON.stringify({ posted, of: entries.length, ids });
})()
```
Each entry looks like `{"ticketNumber":"NTGRTN-87","reference":"","customerID":"44","reportingCodeID":"314","activityTypeID":"2","ticketLink":"…","description":"…","duration":8,"isBillable":false,"isOvertime":false,"startDateTime":"09/02/2026","endDateTime":"09/02/2026"}`.
The response body of each POST is the new entry id (e.g. `430133`). The snippet **stops at the first error**:
`posted` < `of` means the entries after the failing one were not sent. Report it and post nothing more until it is
understood. A network error or a 5xx may still have saved the failing entry, so reload that day's totals before
posting again, then post only the entries that are missing.
`startDateTime`/`endDateTime` use `timekeeper.dateFormat` (`MM/dd/yyyy`: `09/02/2026` is 2 September, not 9 February).
