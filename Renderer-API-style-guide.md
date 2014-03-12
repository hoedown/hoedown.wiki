*FIXME: Make Hoedown actually follow this, and remove that fixme.*  
*FIXME: Write Renderer authoring style guide, API style guide and reference this from there.*

This style guide marks some guidelines on the signatures, nullability
and mutability of renderers, renderer callbacks and their arguments.

## The `hoedown_renderer` struct

The first field is always `void *opaque`, which is passed to the callbacks.

Then the callbacks follow. They must be sorted in three categories:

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

The categories should be placed in the order they appear above.

Then, *child* callbacks (callbacks that are always found inside a *parent*
callback) should be placed immediately after the parent callback, provided
they are in the same category.

## Callbacks

*FIXME: add image*

### Return value

The callbacks should always have `void` as return value.

### Identifier

The identifier should be a series of words, each word consisting of
lowercase letters (`[a-z]`), separated by underscores (`_`).

The name should be structured. If a callback is a child of another
callback, its first words should match those of the parent callback.

Example: `table_row` is always produced inside of `table`, therefore
`table_row` should start with `table`.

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

Please note that, apart from `ob` and `opaque`, anything else is required.
An example can be found in `hrule`, which has signature `void hrule(hoedown_buffer *ob, void *opaque)`.

#### Initialization

A non-null buffer pointer means the parameter *is present* and has a
*valid value*. If an empty string is a valid value for the parameter,
then it may point to a valid, empty buffer.

A non-null buffer pointer always points to a *valid buffer* (where
"valid buffer" means `data` points to `size` valid characters).

#### Required parameters

TODO