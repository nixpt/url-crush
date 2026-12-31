# Changelog

## [0.1.1] - 2026-12-31

- fix: `url_encode` and `url_decode` use UTF-8 bytes, so `é` is `%C3%A9` (#2).
- fix: `url_parse` reads userinfo and bracketed IPv6 hosts, and refuses an invalid scheme or port (#3).
- fix: `route_match` keeps `+` in path segments (#4).
- fix: `url_parse` refuses a port above 65535 (#5).

## [0.1.0] - 2026-12-03

- First public release.
