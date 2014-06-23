*FIXME: Make Hoedown actually follow this, and remove that fixme.*  
*FIXME: Write "Writing a renderer", "API reference", "Renderer callbacks" and reference this from there. Maybe organize the starter page too.

This style guide marks some guidelines on the signatures, nullability
and mutability of renderers, renderer callbacks and their arguments.

## The `hoedown_renderer` struct

You can see its definition in `document.h`, and its fields are described below, in order.

The first field is always `void *opaque`, which is passed to the callbacks.  
Then the callbacks follow. They must be sorted in three categories, in order:

  * **Block-level callbacks** can contain span and low-level callbacks.
    Sometimes they can contain other blocks.

    They are usually mapped to HTML block tags, and in the Markdown source,
    they are separated by one or more empty lines. A Markdown document
    immediately consists of a series of blocks.

  * **Span-level callbacks** can contain span and low-level callbacks.

    They are usually mapped to HTML inline tags, and in the Markdown source,
    they are always found (directly or indirectly) inside a block.

  * **Low-level callbacks** are basic tokens of text, contained by blocks
    or spans.

    They aren't usually mapped to any HTML tag, they count as text nodes.

  * **Miscellaneous callbacks**. At this time, a "header" callback that outputs
    at the start of the rendered output, and a "footer" that outputs at the end.

Note: Then, *child* callbacks (callbacks that are always found inside a *parent*
callback) should be placed immediately after the parent callback, as long as
they're in the same category. As an example, `table_row` is a child of `table`,
and `table_cell` is a child of `table_row`, therefore the correct order of
declaration is: `table`, then `table_row`, and finally `table_cell`.

Note: "Raw" callbacks (`block_html` and `inline_html`) should be declared at the
end of their respective categories.

**All the callbacks must be provided**, except the miscellaneous callbacks.  
The parser doesn't check that a callback is set before calling it.

If there's some callback that is not supported by your renderer, you should
just return 0 from within that callback. Doing so will output the original
Markdown source instead, as if the element hadn't been parsed (see "Return
value" below).

If the feature you don't support is associated with an extension, document it.

## Callbacks

Following is a sample callback signature, whose parts will be discussed below.  
You can find information about a specific callback (purpose, parameters, etc.) in the [Renderer callbacks](renderer-callbacks) page.

*FIXME: add image*

### Return value

The callbacks should always have `void` as return value.  
The only exception are span-level callbacks, which return `int`.  
These callbacks will usually return a non-zero value.

However, returning `0` signals the parser to rewind and output
the Markdown source verbatim, as if it had never been parsed.

### Identifier

The identifier should be a series of words, each word consisting of
lowercase letters (`[a-z]`), separated by underscores (`_`).

The name should be structured. If a callback is a child of another
callback, its first words should match those of the parent callback.

Example: `table_row` is always produced inside of `table`, and so
its identifier starts with `table_`.

### Arguments

The arguments should match the following pattern:

  * `hoedown_buffer* ob` points to the buffer where the callback's
    output should be written. It is assumed to be non-null.

  * Any input parameters. Unless they are passed by value, they are
    marked `const` and must not be modified. They consist of:

    * `hoedown_buffer* content` points to the content of the callback.
      Omitted if the callback cannot contain other blocks. If present,
      it must be non-null (but may be empty).
    * Any *required* buffer parameters (they must never be null).
    * Any *optional* buffer parameters (they can be null).
    * Other non-buffer parameters (flags, numeric values, ...).

  * Finally, the `void *opaque` pointer.

Please note that, apart from `ob` and `opaque`, anything else doesn't need to be present.
An example can be found in `hrule`, which has signature `void hrule(hoedown_buffer *ob, void *opaque)`.

#### Initialization

A non-null buffer pointer means the parameter *is present* and has a
*valid value*. If an empty string is a valid value for the parameter,
then it may point to a valid, empty buffer.

A non-null buffer pointer always points to a *valid buffer* (where
"valid buffer" means `data` points to `size` valid characters).
