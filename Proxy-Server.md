## Proxy Port

If no port is defined, the default ports are:

Scheme | Port
-- | --
http | 80
https | 443
socks4 | 1080
socks5 | 1080

## Authentication

Authentication is only support the HTTP/HTTPS proxy when you need. It seems that Chrome is not to support SOCKS authentication.

## BypassList

### HOST_PATTERN[:PORT]

Match all hostnames that match the pattern HOST_PATTERN. A leading "." is interpreted as a "*.".

Examples: foobar.com, *foobar.com, *.foobar.com, *foobar.com:99, x.*.y.com:99

Pattern | Matches | Does not match
-- | -- | --
".foobar.com" | "www.foobar.com" | "foobar.com"
"*.foobar.com" | "www.foobar.com" | "foobar.com"
"foobar.com" | "foobar.com" | "www.foobar.com"
"*foobar.com" | "foobar.com", "www.foobar.com", "foofoobar.com"

### IP_LITERAL:PORT

Examples: 127.0.0.1:8080, [::1]:80

### IP_LITERAL[/PREFIX_LENGTH_IN_BITS]

Examples: 192.168.1.1/16, 192.168.1.1, fefe:13::abc/33, fefe:13::abc

### <local>

The literal string <local> matches simple hostnames. A simple hostname is one that contains no dots and is not an IP literal. For instance example and localhost are simple hostnames, whereas example.com, example., and [::1] are not.

Example: \<local\>



