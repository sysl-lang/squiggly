# squiggly

A template engine for sysl: text with `{{ … }}` tags in it, rendered against a value. It is the
language juicer's themes are written in — Go templates and Liquid in spirit — ported from the Scala
[squiggly](https://github.com/edadma/squiggly) and improved where the port showed how.

```
dependencies {
  squiggly { git = "github.com/sysl-lang/squiggly", version = "0.3.1" }
}
```

The module is `sh.sysl.squiggly`.

```sysl
import sh.sysl.squiggly.*

main()
    val t = parse("hello.html", "<h1>{{ .title }}</h1>{{ for t <- .tags }} #{{ t }}{{ end }}").unwrap()
    val data = new_obj()

    data.put("title", Str("Notes"))
    data.put("tags", strings_of(["sysl", "templates"]))

    engine().render(t, data) match
        Ok(html) -> print(html)
        Err(e) -> print(e.render())
```

## The language

**Text is copied; a tag is evaluated.** `{{ expr }}` prints a value, `{{- ` trims the whitespace
before the tag and ` -}}` the whitespace after it, and `{{// … }}` is a comment (as is `/* … */`
inside a tag, and `//` to the end of a line).

| tag | does |
|---|---|
| `{{ if c }}…{{ elsif c }}…{{ else }}…{{ end }}` | the first true arm (`else if` is `elsif` too) |
| `{{ for .items }}` / `{{ for x <- e }}` / `{{ for x, i <- e }}` | a list's elements (and indexes), a map's values (or `for k, v <- m`); `else` runs when there are none |
| `{{ with e }}…{{ else }}…{{ end }}` | the body with `.` bound to `e`, if `e` is true |
| `{{ match e }}{{ case 1, 2 }}…{{ case 3 }}…{{ else }}…{{ end }}` | the first case equal to `e` |
| `{{ name := e }}` | sets a variable — one table per render, so a loop can count |
| `{{ define name }}…{{ end }}` / `{{ block name e }}…{{ end }}` | layouts: a block renders its definition, or its own body |
| `{{ return e }}` | stops the render and hands `e` back |

**Expressions**, loosest first:

| | |
|---|---|
| `if c then a else b` | a conditional value |
| `or`, `and`, `not` | `or`/`and` answer the deciding operand: `.title or 'Untitled'` |
| `= != < <= > >= div` | chained: `1 < x <= 9`; `a div b` is "a divides b" |
| `x \| f a` | the pipe puts `x` last: `f a x`; pipes chain |
| `+ - ++`, `* / \ mod`, unary `-`, `^` | `++` joins strings or lists; `\` is integer division; `^` is right-associative |
| `f a b` | a function applied to operands |
| `x.name`, `x[i]` | a field, or a one-argument function; an index (negative counts from the end) |
| `.`, `.a.b`, `$`, `$.a`, `$name`, `name` | the current value, a path from it, the root, a path from the root, a variable, a variable or nullary function |
| `` `e` `` | a lambda, evaluated per element by `filter`, `map`, `sortBy` |
| `1`, `2.5`, `'s'`, `"s"`, `true`, `null`, `[1, 2]`, `{a: 1, 'b c': 2}` | literals |

**A space decides two things, and only those.** `a.b` is a field and `a .b` passes `.b` to `a`;
`xs[0]` is an index and `f [0]` passes a list. And `-1` written with a space before it and none after
is a negative argument — `take -1 .xs` — while `n - 1` and `n-1` subtract.

## The value

```sysl
enum Value
    Null
    Bool(b: bool)
    Int(n: long, text: Option[string] = None)
    Real(x: real, text: Option[string] = None)
    Str(s: string)
    List(items: Buf[Value])
    Obj(entries: Buf[Entry])      // a map that keeps the order it was built in
    Lambda(body: &Expr)
```

- **One `Null`.** A missing key, any field of something missing, and `null` are the same: false,
  printed as nothing. `.page.author.name` is safe to write where there is no author.
- **Two numbers.** Integers stay integers while they can — `6 / 2` is `3`, `7 / 2` is `3.5` — and an
  integer that would overflow continues as a real. `3 = 3.0`. A real prints in its shortest form that
  reads back the same.
- **A number may carry the text it was written as, and prints as that.** A page's `version: 1.10` is
  `Real(1.1, Some("1.10"))` and prints `1.10`; an integer past 64 bits is held as the nearest real and
  prints every digit. `Int(3)` has no text and prints `3`. In a pattern both fields are named:
  `Int(n, _)`.
  - It is still a number: `=`, `<`, `sort`, `distinct`, `match` and `if` look at the value alone, so
    `1.10 = 1.1`. Two integers past 64 bits that round to the same real are therefore equal.
  - The text goes where the value goes: a variable, a list, a map, a loop, a partial, an argument, and
    out of `max`, `min`, `head`, `sort` and the other functions that choose among values.
  - A computed number has none: `1.10 + 0`, `-x`, `sum`, `abs`, `ceil`, `floor`, `round`, `int`,
    `float` and `number` all answer a plain number, so `int .x` prints a document's `0x1F` as `31`.
  - `toString`, `++`, `join`, `querify`, `jsonStr` and `printf '%s'` use the text; `printf`'s number
    conversions use the value.
  - `jsonify` writes the text where it is a JSON number (`1.10`) and the value where it is not (`007`,
    `0x1F`, `+1`, `1_000`), so its output is always JSON.
  - A number written in a template, `{{ 1.10 }}`, is its value and prints `1.1`.
- **False** are `null`, `false`, `0`, `""`, `[]` and `{}`.
- **A map keeps its order**, so `for k, v <- .params` follows the front matter.
- `from_toml` and `from_json` convert those packages' values; TOML's dates become ISO 8601 text, which
  `format` and `unix` read. `new_obj().put(k, v)`, `new_list().push(v)`, `list_of`, `strings_of` build
  one by hand.
- **A JSON whole number that fits 64 bits keeps every digit**, `9007199254740993.0` included. Any
  other number with a fraction, and any whole number past 64 bits, is the nearest real, with its
  digits as its text. `json` writes an exponent out, so `1.50e-2` prints `0.0150` and `1e3` prints
  `1000`. **`from_toml` keeps a
  number's text when it is given `parse_located`'s `toml.Node`**; a `toml.Value` does not hold one.

## The engine

```sysl
val e = engine()                                   // every builtin
e.define("relURL", 1, 1, (c, a) -> ...)            // name, min and max arguments, body
e.partials(name -> ...)                            // Option[Result[Template, TemplateError]]
e.render(t, data)                                  // Result[string, TemplateError]
e.render_layout(baseof, page, data)                // the layout, with the page's `define`s
e.run(t, data, t)                                  // the text and the `return` value
```

A function is `&Fn(*Ctx, Buf[Value]) -> Result[Value, Fail]`; it answers `fail("why")` to refuse,
and the engine places the refusal at the call. `c.apply(lambda, x)` evaluates a lambda and
`c.partial(name, data)` renders a partial, as a builtin of the template's own would.

**A partial answers its text**, so `{{ partial 'card' . }}` prints it and `{{ c := partial 'card' . }}`
keeps it — unless it ran `{{ return x }}`, when it answers `x`.

**Every error is a `TemplateError`**: `message()`, `place()` (`page.html:3:14`), and `render()`,
which quotes the line with a caret under the spot. A parse error says what was expected; an error in
a partial, a block, or a lambda names the line in the template it is written in.

## Builtins

The argument a function works on comes last, so a pipe can supply it.

- **Numbers**: `abs ceil floor round max min sum number int float bool range`
- **Text**: `capitalize lower upper trim ltrim rtrim htmlEscape newline_to_br remove removeFirst
  replace startsWith endsWith split substring truncate urlize slugify urlEncode urlDecode jsonStr
  jsonify toString printf findRE replaceRE`
- **Lists and maps**: `length isEmpty nonEmpty head last tail append prepend reverse distinct compact
  flatten take takeRight drop dropRight slice join contains toSeq keys values sort sortBy intersect
  union symdiff complement filter filterNot map querify default`
- **Dates and the rest**: `format unix partial`

`format` takes `java.time` pattern letters (`yyyy-MM-dd`, `EEEE, MMMM d`, `h:mm a`, `XXX`) and the
names `:date_full`, `:date_long`, `:date_medium`, `:date_short`. `printf` takes C's conversions,
flags, width and precision, and Java's `,` on `%d`. `findRE` and `replaceRE` take POSIX extended
regular expressions.

**Deliberately absent**: `now`, `random` and `shuffle` — a site that renders differently each build
cannot be checked by comparing builds, so a host that wants them defines them. `markdownify`,
`emojify` and `fileExists` belong to the host's Markdown renderer, emoji table and filesystem; this
package opens nothing and reads no clock, and `requires` only `heap`.

## Slugs

`slugify` makes one URL path segment, which is also usable as a file name, from text in any script:

| text | slug |
|---|---|
| `Hello, World!` | `hello-world` |
| `Café au lait` | `cafe-au-lait` |
| `Привет мир` | `привет-мир` |
| `Ελλάδα` | `ελλάδα` |
| `हिन्दी भाषा` | `हिन्दी-भाषा` |
| `I ❤️ sysl 🚀` | `i-sysl` |

- **A letter** is Unicode's General_Category L (`Lu`, `Ll`, `Lt`, `Lm`, `Lo`) or `Nl`, the letter-like
  numbers such as `〇` and `Ⅷ`. **A digit** is `Nd`, in any script, so `²` and `½` are not. Both are
  put in lower case. Everything else, emoji included, breaks the slug with one `-`.
- **A Latin letter loses its accents**, `é` and `ế` to `e`, and `ß æ œ þ ð ø ł đ ħ ŧ ı` are written
  `ss ae oe th d o l d h t i`. A Latin letter with no accent to lose and none of those spellings, such
  as `ŋ` or `ɛ`, stays.
- **A combining mark stays in every other script** (Devanagari vowel signs, Thai tones, Arabic and
  Hebrew points), so pointed and unpointed spellings have different slugs. Other scripts keep their
  accents too: `ά`, `й`.
- The slug is in NFC: composed and decomposed spellings of a text give the same one.
- Variation selectors and the Arabic tatweel are dropped without breaking a word, as are the zero
  width joiner and non-joiner inside a word of another script than Latin.
- Right-to-left text stays in the order it is stored in.
- Different texts can share a slug (`C++` and `C`), and text with no letter or digit is `-`. A host that
  needs unique addresses checks for that. A slug is not shortened, and a file system limits the length
  of a name, usually to 255 bytes; most letters outside ASCII take two or three.

**Encoding.** A slug holds no space and no character that means something in HTML, in a URL or in a
path, so a template can put it in an `href` as it is: a browser percent-encodes the other scripts
itself. Where an ASCII-only URI is required, such as a sitemap, a feed or an HTTP header, pipe it
through `urlEncode`, which turns `привет-мир` into `%D0%BF…-%D0%BC%D0%B8%D1%80`. Name the file with
the slug itself, not the encoded form, because a server decodes the request before it looks the file
up. **Do not pass a slug through `urlize`**: `urlize` drops hyphens, so `привет-мир` becomes
`приветмир`.

## Improvements over Scala squiggly

1. **Application binds tighter than operators, and an argument is one operand.** Scala read `x - 1`
   as the call `x(-1)` and `xs[0]` as the call `xs([0])`; here both mean what they say, and `f x + 1`
   is `(f x) + 1`.
2. **Pipes chain**: `x | f | g a`. Scala's grammar took one.
3. **A tag ends at the delimiter outside any string or map literal**: `{{ '}}' }}` and
   `{{ {a: {b: 1}} }}` work. Scala cut the tag at the first `}}`.
4. **Errors are values with places.** Every parse and render error names the template, line and
   column; Scala threw, and a tag's parse error named a column inside the tag.
5. **`define` is collected when parsing**, and `render_layout(layout, page, data)` uses the page's
   blocks. Scala needed a throwaway render of the page first, and a block a page did not define kept
   the *previous* page's definition.
6. **One `Null`** for null and undefined, and **null-safe paths**: `x.a.b` with `x.a` missing is
   null, where Scala raised "attempt to lookup property of undefined" (`.a.b` was safe, `x.a.b` was
   not).
7. **`or` and `and` answer an operand**, so `.title or 'Untitled'` is a default.
8. **Integers are integers.** BigDecimal printed `1.5 * 2` as `3.0` and `6.02214076e23` as
   `6.02214076E+23`; here `3` and `602214076000000000000000`. (*Changed: LiteralsTests "decimal",
   and TagParserTests "literals/scientific", where `6.02e23` reads `602000000000000000000000`.*)
9. **A negative index counts from the end**: `xs[-1]`. (*Changed: IndexTests 2 and 8, which expected
   an error.*)
10. **`round` takes a half away from zero**: `round 2.5` is `3`. (*Changed: BuiltinTests "round".*)
11. **A string escape `\\` works**; Scala's lexer refused it. **A string or map key may be quoted**:
    `{'two words': 1}`. **Any word may be a field**: `.end`, `.for`.
12. **`case` may list values**: `{{ case 1, 2 }}`. **`else if`** is accepted for `elsif`. **`block`'s
    expression is optional** and defaults to `.`. Text before a `match`'s first `case` must be
    whitespace, which Scala only noted as a todo.
13. **New builtins**: `range`, `keys`, `values`, `sort`, `sortBy`, `jsonify`, `replaceRE`; `max` and
    `min` take one list too; `complement` takes any number of lists; `querify` encodes.
14. **`default` replaces `null` too**, as well as empty and zero, and keeps `false`. Scala's let a
    `null` through.
15. **A variable shadows a function of the same name**, and a variable given arguments says so.
16. **Builtins dropped**, for the reasons above: `now`, `random`, `shuffle`, `fileExists`, `context`,
    `print`, `println`, `markdownify`, `emojify`, and `time` (a date is ISO 8601 text, which `format`
    and `unix` read directly). (*Changed: BuiltinTests' `time`/`now`/`markdownify`/`emojify`/
    `fileExists` tests, rewritten or dropped.*)
17. **Regular expressions are POSIX ERE**, sysl's engine, which has no lazy `+?`. (*Changed:
    BuiltinTests "findRE (with groups)" and "findRE indexed access" use `[^<]+` for `.+?`.*)
18. **Error messages are worded afresh**, each naming a line and a column; where a Scala test expected
    an error, the port expects the same refusal in the new words. A missing value prints as `(null)`,
    not `(undefined)`.

## Migration: Scala squiggly → sysl squiggly

**The templates.** Every layout of juicer's themes and demos, and of sysl's and texish's docs themes
(103 files, in `testdata/corpus/`), parses unchanged, and none relies on a behaviour that changed:
they use no `x -1`, no `f a + b`, no output of an `and`/`or`, no `round`, and no `time`. What to watch for
in a template that is not in the corpus:

- `name -1` is now a call; write `name - 1`. `xs[0]` now indexes.
- `f a + b` is now `(f a) + b`; write `f (a + b)`.
- `{{ a or b }}` prints the operand, not `true`.
- A date is ISO 8601 text: `format 'yyyy' .date` instead of `format 'yyyy' (time .date)`.

**The host (juicer).**

| Scala | sysl |
|---|---|
| `TemplateParser.default.parse(text)` | `parse(name, text)` → `Result[Template, TemplateError]` |
| `new TemplateParser(start, end)` | `parse_with(name, text, start, end)` |
| `new TemplateRenderer(partials, functions = builtins ++ mine)` | `var e = engine()`, then `e.define(...)` per function and `e.partials(loader)` |
| `TemplateFunction(name, arity, { case (con, Seq(...)) => ... })` | `e.define(name, min, max, (c, args) -> ...)`, answering `Ok(v)` or `fail("why")` |
| `TemplateLoader = String => Option[TemplateAST]` | `Loader = &Fn(string) -> Option[Result[Template, TemplateError]]` |
| render the page (to fill blocks), then render baseof | `e.render_layout(baseof, page, data)` |
| `renderer.render(data, ast, out)` | `e.render(t, data)` → `Result[string, TemplateError]` |
| data as `Map[String, Any]`, case classes | `Value`: `new_obj()` + `put`, `from_toml`, `from_json` |
| `NonStrictExpr` argument | `Lambda`, evaluated with `c.apply(f, x)` |
| `problem(...)` / exceptions | `fail("message")`; an error from `c.apply` or `c.partial` passes through with `?` |

juicer defines `relURL`, `absURL`, `relLangURL`, `absLangURL`, `markdownify`, `imageDims`,
`imageVariants`, `srcset`, `asset`, `ogTags` and `i18n` itself, as it did; add `now` if a theme
wants it.

## Tests

`sysl test .` — 190 tests: every Scala squiggly test ported (with the changed expectations above
named where they are), the parse and render errors with their places, every builtin's answer and
refusal, the conversions, slugs in several scripts, and the corpus. The suite passes under
`SYSL_EXTRA_CFLAGS="-fsanitize=address -g"`; the package is pure sysl, so all of it is instrumented.
