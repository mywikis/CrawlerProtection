# CrawlerProtection

Protect wikis against crawler bots. CrawlerProtection denies **anonymous** user
access to certain MediaWiki action URLs and SpecialPages which are resource
intensive.

# Entry-point coverage

| Entry point | Protected |
|---|---|
| `index.php` (page views, action=history, diffs, etc.) | ✅ Always |
| `index.php` (Special pages) | ✅ Always |
| `api.php` (Action API modules) | ✅ Configurable via `$wgCrawlerProtectedApiModules` |
| `rest.php` (REST API paths) | ✅ Configurable via `$wgCrawlerProtectedRestPaths` (MW 1.44+) |

Both `$wgCrawlerProtectedApiModules` and `$wgCrawlerProtectedRestPaths` default to
an empty list so that upgrades do not silently break existing anonymous API
consumers. Operators must opt in to API/REST protection by adding entries.

The same bypass semantics apply on every entry point: registered users and IP
addresses in `$wgCrawlerProtectionAllowedIPs` are always permitted.

# Configuration

* `$wgCrawlerProtectedSpecialPages` - array of special pages to protect
  (default: `[ 'mobilediff', 'recentchangeslinked', 'whatlinkshere' ]`).
  Supported values are special page names or their aliases regardless of case.
  You do not need to use the 'Special:' prefix. Note that you can fetch a full
  list of SpecialPages defined by your wiki using the API and jq with a simple
  bash one-liner like
  `curl -s "[YOURWIKI]api.php?action=query&meta=siteinfo&siprop=specialpagealiases&format=json" | jq -r '.query.specialpagealiases[].aliases[]' | sort`
  Of course certain Specials MUST be allowed like Special:Login so do not block
  everything.
* `$wgCrawlerProtectedSpecialPageParams` - array mapping special page names to
  lists of query parameters (default: `[]`). Anonymous users are denied access
  to a listed special page only when the request carries at least one of its
  parameters with a non-empty value; the page stays available otherwise. This
  is for pages that are useful as a whole but whose parameterized views are
  being enumerated by crawlers, such as single log entries at
  `Special:Log?logid=N`. Special page names are matched like in
  `$wgCrawlerProtectedSpecialPages` (case-insensitive, `Special:` prefix
  optional); parameter names are matched exactly. A single string is accepted
  in place of a one-element list. Malformed entries are logged and ignored.
  `Special:Redirect/logid/N` redirects to `Special:Log?logid=N` and is therefore
  covered as well. Requests without a title, such as `index.php?logid=N`, never
  reach a special page and can be covered by also adding the parameter to
  `$wgCrawlerProtectedQueryParams`:
  ```php
  $wgCrawlerProtectedSpecialPageParams = [ 'Log' => [ 'logid' ] ];
  $wgCrawlerProtectedQueryParams = [ 'target', 'logid' ];
  ```
* `$wgCrawlerProtectedActions` - array of MediaWiki action names to block for
  anonymous users (default: `[ 'history' ]`). Removing `'history'` from this
  list disables protection of the history-listing page but does not affect
  whether individual revisions and diffs are protected (see
  `$wgCrawlerProtectionProtectRevisions` below).
* `$wgCrawlerProtectionProtectRevisions` - when `true` (default), anonymous
  access to individual revisions and diffs (requests using `type=revision`,
  `diff=`, or `oldid=` query parameters) is denied. Set to `false` to allow
  anonymous access to those URLs. This setting is independent of
  `$wgCrawlerProtectedActions`, so you can protect revisions/diffs without
  protecting the history listing page, or vice versa.
* `$wgCrawlerProtectionProtectDiffs` - controls diffs separately from old
  revisions (default: `'inherit'`). A string, one of:
  * `'inherit'` - diffs follow `$wgCrawlerProtectionProtectRevisions`, exactly as
    in earlier versions: `type=revision`, `diff=` and `oldid=` are denied
    together. Only a positive `diff=` or `oldid=` counts, so a URL such as
    `?title=Foo&diff=prev` without an `oldid` is not denied in this mode.
  * `'always'` - diffs are always denied for anonymous users.
  * `'never'` - diffs are never denied by this rule. Unless the diff-only view
    is in effect, a diff renders the full revision below it, so
    `'unlessdiffonly'` is usually the better choice.
  * `'unlessdiffonly'` - diffs are allowed only when MediaWiki renders them
    without the full revision below them (the "diff only" view), which is the
    expensive part of a diff request. Whether that is the case is decided the
    way MediaWiki itself does: the `diffonly` query parameter if present,
    otherwise the `diffonly` user preference. Because
    `$wgDefaultUserOptions['diffonly']` defaults to `0` and anyone can append
    `&diffonly=0` to a URL, diff links only stay allowed if you set the default
    to `1`, and a crawler that adds `&diffonly=0` is denied.

  Any other value is logged as a warning and treated as `'always'`.

  With any mode other than `'inherit'`, a request is a diff only if it has a
  `diff` parameter, of any value (including `prev`, `next` and `cur`, and
  including those without an `oldid`), and its `action` is absent, empty, or
  one that MediaWiki renders diffs for: a plain view, `action=render`, or the
  history compare form's `action=historysubmit` (which submits
  `type=revision&diff=...&oldid=...`). Such a request is handled by this
  setting, and its `oldid` is only the other side of the comparison. With any
  other action, such as `raw` or `edit`, MediaWiki ignores `diff` and shows the
  `oldid` revision, so the `oldid` is checked as an old-revision view instead:
  a positive `oldid` or `type=revision` is denied if
  `$wgCrawlerProtectionProtectRevisions` is `true`.

  To block rendered old revisions but allow cheap diffs:
  ```php
  $wgCrawlerProtectionProtectRevisions = true;
  $wgCrawlerProtectionProtectDiffs = 'unlessdiffonly';
  $wgDefaultUserOptions['diffonly'] = 1; // optional: makes plain diff links diff-only
  ```
* `$wgCrawlerProtectedQueryParams` - array of special-page query parameters
  that are denied for anonymous users when the request has no `title`
  parameter, or an empty one (default: `[ 'target' ]`). A request such as
  `index.php?target=Foo&days=365&limit=5000` carries the filter parameters of
  `Special:RecentChangesLinked` but names no special page, so
  `$wgCrawlerProtectedSpecialPages` does not apply to it: MediaWiki ignores
  the parameters and renders the main page instead. Because each such URL is
  unique it also defeats CDN and reverse-proxy caching, so every request
  reaches the application. MediaWiki always emits a `title` alongside these
  parameters, so their presence without one indicates a crawler-generated
  request. Set to `[]` to disable this check.
* `$wgCrawlerProtectedApiModules` - array of Action API module names to block
  for anonymous users (default: `[]`). Matches both top-level action names
  (e.g. `'compare'`, `'parse'`) and the `prop`, `list`, `meta` and `generator`
  sub-modules of `action=query` (e.g. `'revisions'`, `'recentchanges'`,
  `'backlinks'`). Matching is case-insensitive. Example that
  protects the most common crawler-attractive modules:
  ```php
  $wgCrawlerProtectedApiModules = [ 'compare', 'parse', 'revisions', 'recentchanges', 'backlinks' ];
  ```
* `$wgCrawlerProtectedRestPaths` - array of REST API path glob patterns to
  block for anonymous users (default: `[]`). Each pattern is tested with
  `fnmatch()` with the `FNM_PATHNAME` flag, so `*` matches any single path
  component (it never spans a `/`) and `**` is not supported.

  **Patterns are module-relative: leave out the module prefix.** MediaWiki's
  REST router strips the `rest.php` root *and* the module prefix before the
  path reaches the extension, so `GET /w/rest.php/v1/page/Main_Page/history`
  is matched as `/page/Main_Page/history`. Writing `/v1/page/*/history` - the
  form that appears in an access log - therefore never matches, and no warning
  is emitted. The upside is that one pattern covers every module version:
  `/page/*/history` protects `/v1`, `/coredev/v0` and any future prefix alike.

  Example that protects history and compare endpoints:
  ```php
  $wgCrawlerProtectedRestPaths = [ '/page/*/history', '/revision/*/compare/*' ];
  ```
  REST protection requires MediaWiki 1.44 or later; the setting is silently
  ignored on older versions.
* `$wgCrawlerProtectionUse418` - drop denied requests in a quick way via
  `die();` with
  [418 I'm a teapot](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/418)
  code (default: `false`)
* `$wgCrawlerProtectionAllowedIPs` - array of IP addresses or ranges that are
  always allowed through, even for anonymous requests (default: `[]`). Supports
  single IPv4/IPv6 addresses (`'1.2.3.4'`, `'2001:db8::1'`), CIDR notation
  (`'1.2.3.0/24'`, `'2001:db8::/32'`), and explicit ranges
  (`'1.2.3.1 - 1.2.3.10'`). The client IP is resolved via `WebRequest::getIP()`,
  which handles trusted proxies and `X-Forwarded-For` exactly as the rest of
  MediaWiki does - which also means that an unregistered reverse proxy makes it
  report the proxy address; see
  [Wikis behind a reverse proxy](#wikis-behind-a-reverse-proxy) below. The same
  resolution is used for `index.php`, `api.php` and `rest.php` requests.
* `$wgCrawlerProtectionTreatTempUsersAsAnon` - when `true`, users with
  [temporary accounts](https://www.mediawiki.org/wiki/Help:Temporary_accounts)
  (`$wgAutoCreateTempUser`, available since MediaWiki 1.42) are treated as
  anonymous and subject to protection like any other non-logged-in visitor.
  When `false` (default), temporary-account users are treated as registered
  users and bypass all protection checks. Set to `true` if you do not want
  crawlers that receive a temporary account to bypass protection.
* `$wgCrawlerProtectionTrustXForwardedFor` - when `true`, the IP allowlist also
  matches against the address reported in the `X-Forwarded-For` header
  (default: `false`). See
  [Wikis behind a reverse proxy](#wikis-behind-a-reverse-proxy) below; only
  enable this after reading that section.

Every denial carries an `X-Robots-Tag: noindex,nofollow` header - the pretty
denial page, the raw denial and the 418 response alike - and the pretty page
repeats the same robot policy as a `<meta>` tag, so that well-behaved crawlers
stop re-requesting denied URLs. Denied Action API requests are answered with
HTTP 403, as are denied REST API requests.

## Wikis behind a reverse proxy

When the wiki sits behind a reverse proxy such as HAProxy, nginx or Varnish,
every request reaches PHP from the proxy's address. `WebRequest::getIP()` only
follows `X-Forwarded-For` for proxies MediaWiki has been told to trust, so
until the proxy is declared, `$wgCrawlerProtectionAllowedIPs` (and MediaWiki's
own blocking, rate limiting and `CheckUser` data) sees the proxy address
instead of the visitor's.

The correct fix is a one-line MediaWiki setting rather than an Apache or
extension change - declare the proxy in `LocalSettings.php`:

```php
$wgCdnServersNoPurge = [ '10.0.0.1' ]; // HAProxy address or CIDR range
```

Do this whenever you can: it fixes the client IP wiki-wide, for every feature,
not just for this extension. (Add `$wgUsePrivateIPs = true;` as well if the
visitors you want to allowlist use private addresses.)

For wikis that cannot change that setting, this extension offers a narrower
opt-in fallback that applies to the allowlist only:

```php
$wgCrawlerProtectionTrustXForwardedFor = true;
```

With it enabled, when the connecting address does not match
`$wgCrawlerProtectionAllowedIPs` the *last* entry of `X-Forwarded-For` is
checked as well. Only the last entry is used, because a reverse proxy appends
the address it observed to the end of the chain; any earlier entries may have
been sent by the client. Nothing else in MediaWiki is affected, and the header
can never cause a request to be denied - only allowlisted.

**Only enable this if every request reaches the wiki through exactly one
reverse proxy that unconditionally sets or appends `X-Forwarded-For`.** If the
web server is also reachable directly, or if there are several proxy hops, a
client can forge the header and bypass protection by claiming an allowlisted
address. The same applies when the proxy only fills the header in when it is
absent - HAProxy's `option forwardfor if-none`, for example - because a
client-supplied value then survives as the only entry in the chain. Configure
the proxy to always overwrite the header (HAProxy: plain `option forwardfor`,
nginx: `proxy_set_header X-Forwarded-For $remote_addr`).

# Hooks

## CrawlerProtectionShouldDeny

Runs after CrawlerProtection has decided whether to deny a request, but before
the denial is carried out. Handlers can implement bespoke policy (cookie
checks, proof-of-work, CAPTCHA integration, fingerprint heuristics, crawler
allowlists, ...) without patching this extension.

Parameters:

* `User $user` - the user making the request.
* `WebRequest|null $request` - the current request, or `null` when the entry
  point cannot supply one.
* `string $entryPoint` - the entry point the request arrived through: `'index'`
  for `index.php`, `'api'` for `api.php` or `'rest'` for `rest.php`.
* `string|null $specialPageName` - canonical name of the special page being
  executed, or `null` if the request is not a special page view. Always `null`
  for the `api` and `rest` entry points.
* `bool &$shouldDeny` - whether the request will be denied. Set it to `true` to
  deny a request that would otherwise be allowed, or to `false` to allow a
  request that would otherwise be denied.

Return `false` to stop other handlers from running; the value of `$shouldDeny`
at that point is still honoured. The hook runs for every web request that
reaches CrawlerProtection at any of its entry points (but not on the command
line), including requests by registered users and requests that touch no
protected resource, so handlers must inspect `$shouldDeny` and the request
themselves rather than assuming a denial is pending.

Example, allowing anonymous access when a request carries a secret header:

```php
$wgHooks['CrawlerProtectionShouldDeny'][] = static function (
	$user, $request, $entryPoint, $specialPageName, &$shouldDeny
) {
	if ( $shouldDeny && $request && $request->getHeader( 'X-My-Crawler-Token' ) === $secret ) {
		$shouldDeny = false;
	}
};
```

