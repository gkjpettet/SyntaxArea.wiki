A syntax definition is a [TOML] file that describes to `SyntaxArea` how to highlight a syntax (language).

Examples of definition files can be found in the `Definitions` folder and their effects can be seen within the demo application.

Below is a simplified example of Wren's language definition. The full version can be found within `Definitions/Wren.toml`. Note that it's safest to use TOML's literal strings (`'`) for regex strings to avoid issues with escapes.

## Example

```toml
# Wren syntax definition.
name = "Wren"
engineVersion = "2.0.0"  # This is the minimum SyntaxArea engine version. Note it's a semantic version string.
definitionVersion = "1.0.0" # Optional. Note it's a semantic version string.

# ======================================================
# BLOCK RULES
# These define the start and end of blocks
# ======================================================
[blocks.generic]
# There is only one type of block in Wren. We will name is "generic". The name doesn't really matter.
start = '\{\s*(?:$|//|/\*|\\)|\s*/\*\s*$'
end = '^\s*\}|^\s*\*/'
indent = 1 # How many indents the contents of these blocks should be.

# ======================================================
# CONTEXTS
# ======================================================
[contexts]
# Every context in Wren is case sensitive so we'll set it at the top level.
caseSensitive = true

# Strings
[contexts.wrenString]
regex = '"[^\n]*"'
fallback = 'string' # If the theme doesn't specify a `wrenString` style we'll fallback to the `string` style.

# Escape sequences within strings. Note `wrenEscape` is nested within `wrenString`.
[contexts.wrenString.wrenEscape]
regex = '\\(?:[0\\"%abeefnrtv]|x[0-9A-Fa-f]{2}|u[0-9A-Fa-f]{4}|U[0-9A-Fa-f]{8})'
fallback = 'escape'

[contexts.wrenString.wrenStringInterpolation]
regex = '%\(([^()]*|\((?:[^()]*|\([^()]*\))*\))*\)'
fallback = 'string'

# Raw strings (triple quoted)
[contexts.wrenRawString]
start = '"""' # Marks the start of a match.
end = '"""' # Marks the end of a match.
fallback = 'string'

# Comments
[contexts.wrenComment]
start = '//'
end = '[\n\r]'
fallback = 'comment'

[contexts.wrenMultiLineComment]
start = '/\*'
end = '\*/'
fallback = 'comment' 

[contexts.wrenKeyword]
# Any string in the `keywords` array will be matched as a `wrenKeyword`. The `keywords` array can be used in any context.
keywords = ["as", "break", "class", "construct", "continue", "else", "false", "for", "foreign", "if", "import", "in", "is", "null", "return", "static", "super", "this", "true", "var", "while"]
fallback = 'keyword'

[contexts.wrenNumber]
regex = '-?(?:0x[0-9a-f]+|[0-9]+(?:\.[0-9]+)?(?:e[+-]?[0-9]+)?)'
fallback = 'number'
```

Let's take a closer look at each section more closely.

## Name
The `name` key stipulates the definition's name.

## engineVersion
Mandatory. The `engineVersion` key of the stipulates the **minimum** version of the `SyntaxArea` highlighting engine that this definition requires. The editor will not load the definition if the definition's minimum version exceeds the engine's. It should be a [semantic version] string.

## definitionVersion
This is optional. The `definitionVersion` key is used by authors to record the current version of this definition. It should also be a semantic version string.

## Blocks
`SyntaxEditor` supports automatically indenting code within blocks and can optionally allow the folding of blocks of code. To do this the editor needs to know what constitutes the start and end of a block. For example, in a curly brace language such as Wren, `{` is the start of a block and `}` is the end of a block. We indicate this to the editor in a definition file using the `[blocks]` table.

A definition may provide no block markers (for example plain text or Markdown doesn't really have the concept of blocks) or any number of blocks so long as each block type is specified within its own table inside the `blocks` table. This is useful for languages such as Xojo which have blocks demarcated with lots of different keywords (`do...loop`, `if...end if`, etc).

A block table must have both a `start` and an `end` key. Each of these should be a regular expression string that specifies the start and end of a block respectively. Each block table must also specify an integer `indent` key which tells the editor how much to indent a block. Typically you will set this to be `1`.

### Block conditions
Let's take a look at the Xojo definition's interface block definition:

```toml
[blocks.interface]
start = '^\s*(protected\b|private\b)?\s*interface\b<'
end = '^\s*end\s+interface\b'
indent = 1
startState = 'insideInterface'
endState = ''
endCondition = 'insideInterface'
```

This is a more complex definition that introduces the concept of `startState`, `endState` and `endCondition`. What this definition does is say that if an interface block is encountered by the editor then its content should be indented by no more than `1`. It achieves this by setting the editor's state to `"insideInterface"` when the block begins and keeping that state until the end of the interface is encountered. By default, the current state of the editor is `""`. This means that any other block definition that is encountered whilst the state is `"insideInterface"` will be ignored. I'll be completely honest here, since `SyntaxArea` has its origins from `CustomEditField`, I ported this part of the engine and don't fully understand its implementation. Needless to say, most definitions do not need this feature.

## Symbols
The `[symbols]` table is optional.

Symbols are tokens that can be matched by the editor using a regex pattern specified in the definition file. Unlike highlight contexts (see later) these matches are not styled but can be used to navigate through the document in the editor.

Here's a snippet from the Xojo definition:

```toml
[symbols.class]
regex = '^\s*(?:protected\b|private\b)?\s*class\s+\w+\s*'

```
Here we have a symbol called "class" that will find all class definitions in the text and keep a reference to where they are in the document. In the demo app you can click the symbol navigator in the bottom right to see all class definitions. Clicking on one will jump to the line in the document that the symbol occurs on.

Notice that the regex pattern is contained within a key named `regex`. The regular expression in the example looks for the an optional `protected` or `private` keyword at the start of a line (forgiving preceding whitespace) followed by any optional whitespace and then the `class` keyword.

## Contexts
Contexts are the meat of a definition file. Every definition file should have a `[contexts]` table and at least one subtable within it. You can specify the case-sensitivity of all searches within a context using the `caseSensitive` key which should be set to either `true` or `false`. This setting can be overridden by individual highlight contexts within the main context (see below).

### Highlight contexts
The `[contexts]` table should contain one or more highlight Context tables. 

Each highlight context table describes some text that can be styled by a theme within the editor. Let's take a closer look at a simple highlight context for Wren that matches a comment:

```toml
[contexts.wrenComment]
start = '//'
end = '[\n\r]'
fallback = 'comment'
```

As you can see, everything between `//` and the end of the line will be captured as a `wrenComment`.

Each highlight context needs a unique name (afterall it will be a subtable with the `[contexts]` table. It's highly recommend that you prefix the name with the name of the language. For example, the highlight context that defines comments in Wren is named `wrenComment` rather than `comment`. This is important for extensions (defined later).

You can also provide a _fallback_ name for a highlight context. Take the example above. If the theme currently in use by the editor doesn't define a style for a token named `wrenComment` then it would check to see if it has a style named `comment` instead. If it did it would fallback to using that styling data. If you don't provide a fallback or if neither the original name or the fallback style are available then the default theme style is used for the token.

You must provide a regex pattern for each highlight context that represents the whole token. This can either match on a single line (using the `regex` key) or can span multiple lines using the `start` and `end` keys as in the example above.

In the above example the highlighting engine will try to match two `//` characters. If it does it will match everything after it up until the pattern in `end` which in this case is a new line.

### Nested highlight contexts
It's perfectly reasonable to nest highlight contexts. Take a look at the snippet below taken from the `HTML.toml` definition in the demo app:

```toml
[contexts.htmlTag]
fallback = 'tag'
regex = '(<[^!>]*>)'

[contexts.htmlTag.htmlStringInTag]
fallback = 'string'
regex = '''("[^"><]*")'''
```

 In this example the highlighter will first find a HMTL tag (e.g. `<div name="main">`) and mark it as a `htmlTag` (falling back to `tag` if the theme doesn't have a style named `htmlTag`). Then the highlighter will take the string matched by the regex in `regex` and forward it for processing to any sub contexts (i.e. nested highlight contexts). In this case it will look for characters encased within double quotes. If it finds any it marks them as `htmlStringInTag` tokens for further styling.

## Definition extensions
A powerful feature of `SyntaxArea` is its ability to extend one definition with the contents of another definition. Let's take a look at what this looks like, this time with a snippet from the `Markdown.xml` definition for code fences:

```toml
[contexts.xojoCodeFence]
start = '^```xojo[ ]*\n'
end = '^```(\n|$)'
fallback = 'codeFence'
extension = 'xojo'
```

Notice the `extension = 'xojo'` entry. What this does is when the definition is **first loaded from TOML** the editor that the definition belongs to will ask the host application (via the `SyntaxArea.Editor.RequestDefinitionExtension(name)` event) for the `SyntaxArea.HighlightDefinition` corresponding to `name`. In this case, the host will be asked for a definition for `'xojo'`. If the host app doesn't have a definition for that language it returns `Nil`. Since this is only done once when the definition is first loaded there is no performance impact whilst typing from the use of extensions. The editor will then inject all highlight contexts defined in the `'xojo'` definition into the `'xojoCodeFence'` context.

In this specific example what will happen is that the engine first matches all text that is flanked by ```` ```xojo ```` and ```` ``` ````. It will then pass the matched text to the contexts defined in the `'xojo'` definition. This allows us to highlight Xojo code within a Markdown code fence. Pretty cool right?

It should be clear now why I recommend giving every highlight context name a language-specific prefix as it makes styling easier.

I encourage you to look through the `Markdown.toml` and `HTML.toml` definition files as they both make heavy use of extensions.

[TOML]: https://toml.io
[semantic version]: https://semver.org