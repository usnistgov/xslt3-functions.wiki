Some examples of XPath 3.1 idioms

For reference:

- [XPath 3.1 W3C Recommendation](https://www.w3.org/TR/xpath-31/)
- [Saxon 12 XPath documentation](https://www.saxonica.com/html/documentation12/expressions/index.html)

## Path expression as conditional

XPath doesn't have a simple (`if ... then`), only an `if ... then ... else` - but it often doesn't need one.

Consider  `@attr/'value'`, which returns a string ("value") only when an attribute `@attr` is found, as the last step is not evaluated without any context. This is effectively the same as `if (exists(@attr)) then 'value' else ()`, returning the string or the empty sequence.

This works because the last step of a path does not have to return a node. Sequences of any type of data object including strings can be produced by a path. Since values cannot provide evaluation context for subsequent steps, they must be at the end of the path.

## Evaluation in path step context

Similarly, `if (exists(@attr)) then concat(@attr,'_value') else ()` can be rewritten as `@attr/concat(.,'_value')` or `@attr/(. || '_value')` using the string concatenation operator `||`.

A somewhat different result comes back from `(@attr,'value') => string-join('_')`. This expression returns plain `'value'` if no `@attr` is available.

## Dynamic evaluation context

Another application of this principle is to chain function calls that return nodes --

`path/to/node/x:jump(.)/targeted/@attr` trusts that (the function) `x:jump()` returns nodes, which serve as context for evaluating the remaining steps `targeted/@attr`, short for `child::targeted/attribute::attr` (potentially in a remote document or bound variable).

This kind of application is a good reason to use type declarations when defining functions such as `x:jump()`, as the compiler will help ensure the soundness of these expressions.

## Positional filter on sequence for fallback logic

`(path/to/node,'fallback')[1]` selects the first node selected by `path/to/node`, or the string `'fallback'` when the path `path/to/node` fails. The `()` produces a sequence, on which the positional predicate operates as a numeric (1-based) index.

This is because `($seq1,seq2)[1]` returns the first item in `$seq1`, or in `$seq2` only when `$seq1` is empty. Because XPath sequences do not contain sequences, two sequences insequence are evaluated as a single sequence of all their members in the given order, including the duplicates if values or nodes are given in both. Thus, `((a, 'b', $c), (d, 'efg'), b)` is `(a, b, $c, d, 'efg', b)`. Since XPath 3.1 we also have arrays - not the same!

So `(@att,'value')[1]` returns `@att` when such a node is available (in the evaluation context), `'value'` (a string) when not.

## New operators

XPath 1.0 did not have any of these operators:

- `||` - string concatenation
- `!` - mapping operator (sequence items)
- `=>` ('arrow operator') - applies functions to sequences
- `?` lookup operator for maps and arrays
- range operator - `1 to 20` returns `(1,2,3 ... 20)`

### Type-safe comparisons

Also, comparison operators `eq`, `le` (less-than-or-equal), `gt` (greater-than) are now available as alternatives to `=`, `<=` and the rest.

The old XPath 1.0 comparators still work, supporting both implicit type casting (so `'1'=1` is true), and 'existential quantification' over sequences, so that `1=(1,10,100)` is also true.

Because the new operators can only work on singletons, and require data types for comparison, they provide better protection against bugs in your code (due to incorrect assumptions around paths and data structures), some of which are hard to find.

### Filtering sequences

In XPath 3.1, the filter expression `[expr]` can be used on any sequence, not only on sequences of nodes.

For example, if `$stamping` is bound to a Boolean value, `current-date()[$stamping]` returns a string with the current date when `$stamping` is true, but an empty sequence otherwise.  Keep in mind that the context of evaluation is each sequence member being filtered.

## Workarounds for XPath gotchas

### `//` operator confusion

As defined in XPath, the `//` operator doesn't always work the way it is expected, reaching descendant nodes. For example, `//e[1]` in XPath does not return a single `e` element except in documents where `e` elements appear only in one place.

If confused about this, consider using the descendant axis instead: `/descendant::e[1]`.

The difference is a little easier to see if `//e` is expanded into an equivalent expression: `/descendant-or-self::*/child::e[last()]`. From this variant it can be seen that the filter expression `[1]` (equivalent to `[position() eq 1]`) operates not on the collection of `e` elements in the document as a whole, but rather on each set of *child* `e` elements, as appearing in their parents. Accordingly the expression returns as many `e` elements as there are *parents* of `e` elements in the document, each parent then bringing back its `child::e[1]`.

### flip side of this

When a positional predicate is nowhere to be found, `//` and `descendant::` are for practical uses the same.

If the question is why do we have both, the answer is a little deep....

## Learning long syntax

Even in XPath 3.1 the following is mostly true:

- `.` can be expanded to `self::node()` or `self::item()`
- `..` can be expanded to `parent::node()`
- `//x` can be expanded to `descendant-or-self::node()/child::x`
= `@` can be expanded to `attribute::`
- An XPath step with no explicit axis assumes a `child::` axis

### examples

- `@boo` = `attribute::boo`
- `boo/@hoo` = `child::boo/attribute::hoo`
- `following-sibling::henhouse/egg` = `following-sibling::henhouse/child::egg`
- `.//nodes` = `self::node()/descendant-or-self::node()/child::nodes`

---
