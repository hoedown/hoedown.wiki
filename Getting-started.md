Hoedown is very easy to use. Just install it onto your project
as [explained](https://github.com/hoedown/hoedown#install) in the `README`,
and keep reading.

## Simple use

To render Markdown with Hoedown, you first need a *renderer*.  
If you want HTML, you can use Hoedown's own HTML renderer:

``` c
#include "hoedown/html.h"
...

hoedown_renderer *renderer = hoedown_html_renderer_new(0, 0);
```

Then you need to create a *document parser*:

``` c
hoedown_document *document = hoedown_document_new(renderer, 0, 16);
```

Now, to render some Markdown:

``` c
hoedown_buffer *html = hoedown_buffer_new(16);
hoedown_document_render(document, html, <markdown_text>, <markdown_length>);
```

And that's it! The rendered HTML is in `html`. You can render as many times as you like.  
When you finish, don't forget to free things:

``` c
hoedown_buffer_free(html);
hoedown_document_free(document);
hoedown_html_renderer_free(renderer);
```

## Using extensions

By default Hoedown parses pure Markdown, but it's able to recognize several *extensions* such as tables, autolinking, footnotes...

You can enable them by passing a combination of [`hoedown_extensions`](https://github.com/hoedown/hoedown/blob/master/src/document.h#L17) when creating the parser:

``` c
unsigned int extensions = HOEDOWN_EXT_TABLES | HOEDOWN_EXT_UNDERLINE;
hoedown_document *document = hoedown_document_new(renderer, extensions, 16);
```

## Customizing the HTML

The HTML renderer accepts some [flags](https://github.com/hoedown/hoedown/blob/master/src/html.h#L14) as well:

``` c
unsigned int flags = HOEDOWN_HTML_HARD_WRAP | HOEDOWN_HTML_ESCAPE;
hoedown_renderer *renderer = hoedown_html_renderer_new(flags, 0);
```

## Other things...

Hoedown can do more! To create a custom renderer, use the included autolinker, escaping functions, JSON output, etc. see the [full API](#).

<!-- TODO: link pending -->