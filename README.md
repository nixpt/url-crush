# url

Pure-Crush URL parser/formatter, percent-encoding, query-string codec, and path route matcher (zero capabilities).

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "url"
git  = "https://github.com/nixpt/url-crush"
tag  = "v0.1.0"
```

then `import url` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Percent-encoding

`url_encode` percent-encodes the UTF-8 bytes of every character outside the RFC 3986 unreserved
set (`A-Z a-z 0-9 - . _ ~`), so `url_encode("café")` is `caf%C3%A9`. `url_decode` reads `%XX`
escapes as UTF-8 bytes and `+` as a space (form encoding). A `%` not followed by two hex digits is
kept as it is, and invalid UTF-8 becomes U+FFFD, one per maximal invalid subsequence (the WHATWG
Encoding Standard's rule, which browsers and Python's `unquote` follow).

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
