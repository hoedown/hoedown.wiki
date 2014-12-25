These guidelines describe how security is handled in Hoedown.


## Server-side security

Assuming that:

  - input is restricted to a reasonable length
  - security parameters (currently `max_nesting`) are set as necessary

Hoedown must be able to render *any* input, no matter the flags or renderer used, without segfaulting, leaking, reserving excessive memory, or entering in infinite loops.

Hoedown must never leave its internal state modified in a way that affects the next render output.

Please note: this section only applies to the parser and the officially maintained renderers; crashes or leaks can occur in a custom renderer and Hoedown provides no protection against that.


## Client-side security

Hoedown makes no efforts to improve security of the generated output (i.e. sanitization). This can (and should) be accomplished using dedicated products such as [Lanli](https://github.com/hoedown/lanli) (for HTML sanitization) in combination with Hoedown.

However:

  - Provided the input is correct UTF-8, Hoedown must produce correct UTF-8.
  - Provided the inline HTML in the input Markdown is well formed, Hoedown must produce well formed HTML.

Also, Hoedown itself doesn't generate control characters other than U+000A (newline), so if the input is free of these, the output will also be.