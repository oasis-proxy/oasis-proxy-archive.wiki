
## Internal Rules

### Wildcard Domain

Besides supporting the ? wildcard for a single character, The difference from bypass rules(HOST_PATTERN[:PORT]) is:
- Do not support the PORT
- a leading "." and a leading "*." can match both the root domain and sub domain.

Pattern | Matches | Does not match
-- | -- | --
".foobar.com" | "www.foobar.com", "foobar.com" | "abcfoobar.com"
"*.foobar.com" | "www.foobar.com", "foobar.com" | "abcfoobar.com"
"**.foobar.com" | "www.foobar.com" | "foobar.com"
"foobar?.com" | "foobar1.com" | "www.foobar1.com", "foobar.com"
"*foobar.com" | "foobar.com", "www.foobar.com", "foofoobar.com"

### Regular expression

Regular expression string.

Example: (?:^|\.)github\.com$

### IP/CIDR

IP_LITERAL[/PREFIX_LENGTH_IN_BITS]

Examples: 192.168.1.1/16, 192.168.1.1, fefe:13::abc/33, fefe:13::abc

## External Rules

Compatible with AutoProxy rules file.

### Start With "||"

A domain rules.

Pattern | Matches | Does not match
-- | -- | --
\|\|google.com | google.com, www.google.com | abcgoogle.com


### Start With Single "|"

Specifying protocols rule. It should be start |https:// or |http://, whick would be matched the url(not domain)

Example: |https://google.com/search=


### Start With "/"

Regular expression rules, that conforms to JavaScript language, which should be surrounded by /.

Example: /(?:^|\.)github\.com$/

### Http URL rule

Http URL rule. No special symbols are used at the beginning. Wildcard text will be used to match URLs with the http protocol.

Pattern | Matches | Does not match
-- | -- | --
google.com | http://google.com, http://www.google.com | https://google.com

### Start With "@@"

Bypass rule, which means the rule should be set 'direct' with no proxy.

Example: @@||google.com, @@||github.com

### Start With "!"

A Comment.

Example: !This is just a meaningless comment.

## Reject Rules

Compatible with AutoProxy rules file.

You can refer to the explanation of External rules above. **And avoid using @@ rules.**

