Hoedown tries to adhere as much as possible to the targeted CommonMark spec, but there are little details in which Hoedown is known to deviate from the spec, usually because of [security](https://github.com/hoedown/hoedown/wiki/Security-in-Hoedown). All differences are documented here.

#### 1. Nesting limit

Hoedown limits the maximum depth at which the input can nest, through the parameter `max_nesting`. This limit is *shared* among both block and inline nesting, and when exceeded, Hoedown may not parse part of the subsequent input as a CommonMark-compliant parser would.

The limit is there to prevent against attacks through malicious input that would cause Hoedown to crash or block for a very long time. By default, `max_nesting` is set to 16, which is high enough that you'll never hit it when you're writing Markdown.

If the input comes from a trusted source, you can effectively disable the limit by setting it to a very high value, like 10000.

#### 2. Emphasis delimiter run limit

If an emphasis delimiter run (that is, a series of `*` or `_` consecutive characters) is found in the input, and it has more than `2 * max_nesting` characters of length, the delimiter will be ignored for emphasis parsing.

You probably will never hit the limit, but it prevents against input with very long delimiter runs, that would take a lot of time to parse. If the input comes from a trusted source, you can effectively disable the limit by setting `max_nesting` to a very high value, like 10000.

#### 3. NUL not stripped

CommonMark states that parsers should strip the NUL character (U+0000) from the input, but Hoedown leaves them intact.

I found no real reason to strip NULs from the input. Maybe that statement was added because CMark returns a `const char *`, and as such the output cannot have NULs. In Hoedown though, the API allows for receiving and returning *any* string --no matter the characters in them-- so that's not necessary.

This could be meant as a security measure, to protect hacky code which isn't prepared to work with NULs. But Hoedown explicitely does not target security on the output (see *Security in Hoedown*), so features like this are out of scope. If your code cannot handle NUL bytes, you should remove them from Hoedown output yourself.

#### 4. Images' alternative text is HTML

(This isn't technically a difference from CommonMark and it doesn't affect compliance. It only affects the official HTML renderer; you can overcome this by using your own renderer.)

CommonMark recommends that when rendering HTML, only the unformatted text is used for the `alt` attribute in images, so most parsers will render `![*foo*](bar)` as:

    <img alt="foo" src="bar" />

Hoedown's official HTML renderer doesn't follow that recommendation, because it'd require collecting an AST before rendering output, decreasing performance. Therefore, Hoedown renders the same input as:

    <img alt="<em>foo</em>" src="bar" />

If you need the first behaviour, you can use an AST renderer to achieve it.