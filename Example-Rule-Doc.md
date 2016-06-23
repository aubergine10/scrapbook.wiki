> This is a draft example of updated rule doc style.
>  
> For more details, see [Rule Documentation Style Guide](Rule Style Guide)
> 
> Provide feedback here: https://github.com/eslint/eslint/issues/6465

# Quoting Style for Property Names (quote-props)

## Overview

Enforce a quoting policy for property keys within object literal definitions. See [Rationale](#rationale) for reasoning.

> Default behaviour: All property keys must be quoted.

There are four main behaviours ([always](#always), [as-needed](#as-needed), [consistent](#consistent) and [consistent-as-needed](#consistent-as-needed)), plus modifiers for specific scenarios such as [numeric](#numbers) and [keyword](#keywords) keys.

## Dependencies

> This section automatically added during website build process. Deps include ESLint version, environment, etc.
> 
> Is there also a need to allow custom deps to be added for specific rules (e.g. allow a "Dependencies" section in the markdown and then add in the auto-generated info when published)?

## Options

```
"quote-props": [ "<level>", "<behavior>", { "<modifier>": <value> } ]
```

- **level:**
  * **`"off"`** _(default)_ - ignore violations
  * `"warn"` - violations generate warnings
  * `"error"` - violations generate errors (exit code `1`)
- **behavior:**
  * [**`"always"`**](#always) _(default)_ - quotes always required
  * [`"as-needed"`](#as-needed) - ensure necessary quotes, prevent useless quotes
  * [`"consistent"`](#consistent) - consistent quoting per object; if quotes are used for one key they must be used for all keys of that object
  * [`"consistent-as-needed"`](#consistent-as-needed) - prevent useless quoting if no keys for an object need quotes, otherwise same as `"consistent"`
- **modifier:** - _applicable to `"as-needed"` and `"consistent-as-needed"` behaviors_
  * [`"keywords"`](#keywords) - if **`false`** _(default)_, keys named with reserved words (eg. `{new: 'bar'}`) don't require quotes. If `true`, keys named with reserved words must be quoted (eg. `{"new": 'bar'}`).
  * [`"numbers"`](#numbers) - if **`false`** _(default)_, numeric property keys will be ignored. If `true`, numeric property keys must be quoted.
  * [`"unnecessary"`](#unnecessary) - if **`true`** _(default)_, useless quotes will be reported. If `false`, useless quotes will be ignored - this is useful when you _only_ care about quoting keys named with reserved words (see `"keywords"` option above).

### Usage

This rule can be enabled/disabled at file, block and project level. Defaults (shown below) are used for any unspecified options.

File and block level - Inline block comments:

```js
/* eslint "quote-props": [ "off", "always", {
  "keywords": false,
  "numbers": false,
  "unnecessary": true
} ] */
```

Project level - JSON object in an `.eslintrc` or `package.json` file:

```json
"quote-props": [ "off", "always", {
  "keywords": false,
  "numbers": false,
  "unnecessary": true
} ],
```

See [Configuring Rules](../user-guide/configuring#configuring-rules) for more details.

## Examples

### always

Behavior: Quotes must always be used.

**Invalid** patterns for the `"always"` behavior:

```js
/* eslint "quote-props": [ "error", "always" ] */

var object = {
  foo:     "bar",
  1e2:     42,
  true:    false,
  null:    true,
  qux-bah: true
};
```

**Valid** patterns for the `"always"` behavior:

```js
/* eslint "quote-props": [ "error", "always" ] */

var object1 = { // double quotes
  "foo":     "bar",
  "1e2":     42,
  "true":    false,
  "null":    true,
  "qux-bah": true
};

var object2 = { // single quotes
  'foo':     "bar",
  '1e2':     42,
  'true':    false,
  'null':    true,
  'qux-bah': true
};

/* eslint-env es6 */
var object3 = {
  // ES6 method shorthand doesn't need quotes
  foo() {
    return;
  }
};
```

### as-needed

Behavior: Ensure mandatory quotes, warn about useless quotes.

Modifiers: [keywords](#keywords), [numbers](#numbers), [unnecessary](#unnecessary)

**Invalid** patterns for the `"as-needed"` behavior:

```js
/* eslint "quote-props": [ "error", "as-needed" ] */

var object = {
  'foo':   "bar",
  "true":  false,
  "null":  true,

  qux-bah: true
};
```

**Valid** patterns for the `"as-needed"` behavior:

```js
/* eslint "quote-props": [ "error", "as-needed" ] */

var object1 = {
  // identifiers don't need quotes
  // see: "unnecessary" modifier
  foo:   "bar",

  // keywords don't need quotes
  // see: "keywords" modifier
  true:  false,
  null:  true,

  // must always be quoted, regardless of behavior
  "qux-bah": true,

  // numbers can be quoted or unquoted
  // see: "numbers" modifier
  1e2:   42,
  "1e2": 42
};

/*eslint-env es6*/
var object2 = {
  foo() {
    return;
  }
};
```

### consistent

Behavior: If any property is quoted, all other properties for that object must also be quoted.

> **Note:** Where mandatory quotes are required, eg. for `"qux-bah"`, they are always enforced and, as a result, will cause all other properties for that object to require quotes.

**Invalid** patterns for the `"consistent"` behavior:

```js
/* eslint "quote-props": [ "error", "consistent" ] */

var object1 = {
  foo: "bar",
  baz: 42,
  "qux-bah": true
};

var object2 = {
  'foo': 'bar',
  baz: 42
};
```

**Valid** patterns for the `"consistent"` behavior:

```js
/* eslint "quote-props": [ "error", "consistent" ] */

var object1 = {
  "foo": "bar",
  "baz": 42,
  "qux-lorem": true
};

var object2a = {
  'foo': 'bar',
  'baz': 42
};

var object2b = {
  foo: 'bar',
  baz: 42
};
```

### consistent-as-needed

Behavior: Warn if all quotes for an object are usless, otherwise same behavior as [`"consistent"`](#consistent).

Modifiers: [keywords](#keywords), [numbers](#numbers), [unnecessary](#unnecessary)

**Invalid** patterns for the `"consistent-as-needed"` behavior:

```js
/* eslint "quote-props": [ "error", "consistent-as-needed" ] */

var object1 = {
    foo: "bar",
    "baz": 42,
    "qux-bah": true
};

var object2 = {
    'foo': 'bar',
    'baz': 42
};
```

**Invalid** patterns for the `"consistent-as-needed"` behavior:

```js
/* eslint "quote-props": [ "error", "consistent-as-needed" ] */

var object1 = {
    "foo": "bar",
    "baz": 42,
    "qux-bah": true
};

var object2 = {
    foo: 'bar',
    baz: 42
};
```

### keywords

> Modifier for [`"as-needed"`](#as-needed) and [`"consistent-as-needed"`](#consistent-as-needed) behaviours.

* **`false`** _(default)_ - ignore keyword names
* `true` - ensure quoting of keyword names

**Invalid** patterns for the `{ "keywords": true }` modifier:

```js
/* eslint "quote-props": [ "error", "as-needed" {
  "keywords": true
} ] */

var x = {
    true: 1,
    null: "foo"
};
```

**Valid** patterns for the `{ "keywords": true }` modifier:

```js
/* eslint "quote-props": [ "error", "as-needed" {
  "keywords": true
} ] */

var x = {
    'true': 1,
    "null": "foo"
};
```

### numbers

> Modifier for [`"as-needed"`](#as-needed) and [`"consistent-as-needed"`](#consistent-as-needed) behaviours.

* **`false`** _(default)_ - ignore numeric names
* `true` - ensure quoting of numeric names

**Invalid** patterns for the `{ "numbers": true }` modifier:

```js
/* eslint "quote-props": [ "error", "as-needed" {
  "numbers": true
} ] */

var object = {
    100: 42,
    1e2: 42 // String(1e2) === "100"
}
```

**Valid** patterns for the `{ "numbers": true }` modifier:

```js
/* eslint "quote-props": [ "error", "as-needed" {
  "numbers": true
} ] */

var object = {
    "100": 42,
    "1e2": 42
}
```

### unnecessary

> Modifier for [`"as-needed"`](#as-needed) and [`"consistent-as-needed"`](#consistent-as-needed) behaviours.

* **`true`** _(default)_ - warn about unnecessary quotes
* `false` - ignore unnecessary quotes

**Valid** patterns for the `{ "unnecessary": false }` modifier:

```js
/* eslint "quote-props": [ "error", "as-needed" {
  "unnecessary": false
} ] */

var obj = {
  // unnecessary quotes ingored
  "foo":  "bar",
  "true": false,
  'null': true
};
```

## Rationale

When defining object literals, keys (property or method names) can be specified in various forms.

For example, these objects are equivalent:

```js
var object1 = {
  property: true
};

var object2 = {
  "property": true
};
```

Both forms are valid, and in most cases it doesn't matter which form you use. However, there are some situations where you _must_ use quotes, and other situations where you _should_ use quotes...

### Keywords (ES3)

In ECMAScript 3 JavaScript engines, such as IE8, [keywords](https://mathiasbynens.be/notes/reserved-keywords) _**must** be quoted_, for example:

```js
var object = {
  if: false, // error
  "if": true, // OK

  while: false, // error
  "while": true // OK
}
```

> **Note:** This restriction was formally removed in ECMAScript 5.

### Non-identifier characters

Strings containing non-identifier characters _**must** be quoted_ in all versions of ECMAScript, for example:


```js
var object = {
  foo bar: false, // error
  "foo bar": true, // OK

  foo-bar: false, // error
  "foo-bar": true // OK
}
```

Some unicode characters are allowed without quotes, others aren't (and there are inconsistencies between different ECMAScript and Unicode versions):

```js
var wat = {
  ಠ_ಠ: true, // OK

  😜: false, // error
  "😜": true, // OK
}
```

### JSON

Property names in JSON _**must** always be quoted, with double quotes_.

```json
{
  foo: false,
  'bar': false,
  "quux": true,

  123: false,
  "123": true
}
```

> **Tip:** Use the [quotes rule](./quotes) to enforce double quotes.

### Numeric keys

When using numbers as property keys, you _**should** quote_ them; consider this example:

```js
var object = {
  1e-2: 1,
  .01:  2,
  0.01: 3
};
```

Property names must be strings, so in the example above `String(1e-2)` is `"0.01"`, `String(.01)` is `"0.01"`, and `String(0.01)` is also `"0.01"` - we have tree "0.01" properties in the same object!

> In `'strict mode'`, you'd get a "Duplicate data property in object literal not allowed in strict mode" error. When not in `'strict mode'`, the properties would overwrite each other, and trying to access any of them would return `3` (because in reality you only have one string key with multiple ways to reference it):

```js
object[1e-2] // 3
object[.01] // 3
object[0.01] // 3
object["0.01"] // 3

object["1e-2"] // undefined
object[".01"] // undefined
```

There are also issues with the old notation for octal numbers in ES5 environments, if you're using strict mode:

```js
var object = {
  012: false, // OK in ES5, error if in 'strict mode'
  0o12: true, // OK in ES6, error in ES5 and earlier

  // rookie mistake to align numbers with 0 left padding
  01: 'a', // 01 is octal in ES3/5
  02: 'b', // 02 is octal in ES3/5
  // ...
  10: 'j' // 10 is decimal
};
```

### Readability

Quoted properties aid reasoning about the code. Consider this example:

```js
var foo = 'bar';

var object1 = {
  foo: 'bar'
}

var object2 = {
  "foo": 'bar'
}
```

Developers who are new to JavaScript could mistakenly think `object1` is `{ 'bar': 'bar' }`, whereas `object2` makes it much more obvious that it's actually `{ "foo": 'bar' }`.

## Recommendations

Use this rule for:

* **ES3 environments:** Ensure quoted keywords (if using `"as-needed"` or `"consistent-as-needed"` behavior, you'll also need the [`"keywords"`](#keywords) modifier)
* **Style guidelines:** Enforce desired quoting behavior, often in conjunction with the [quotes rule](./quotes).
* **Disambiguation:** Avoid issues discussed in [Rationale](#rationale) (if using `"as-needed"` or `"consistent-as-needed"` behavior, consider using the [`"numbers"`](#numbers) modifier)

Related rules:

* [computed-property-spacing](./computed-property-spacing) - enforce consistent spacing inside computed property brackets
* [key-spacing](./key-spacing) enforce consistent spacing between keys and values in object literal properties
* [no-useless-computed-key](./no-useless-computed-key) - disallow unnecessary computed property keys in object literals
* [object-property-newline](./object-property-newline) - enforce placing object properties on separate lines
* ES6: [object-shorthand](./object-shorthand) - require or disallow method and property shorthand syntax for object literals
* [quotes](./quotes) - enforce consistent use of 'single' or "double" quotes

Further reading:

* [Reserved words as property names](http://kangax.github.io/compat-table/es5/#Reserved_words_as_property_names)
* [Unquoted property names / object keys in JavaScript](https://mathiasbynens.be/notes/javascript-properties)

## Contributing

> This section automatically generated when publishing to website. Content below is just rough example.

If you notice something we've missed or could be improved on, you can help us by editing the [documentation](#) rule ([guide](Contributing Documentation)) or [source code](#) ([guide](#)) to make it better. If you run in to problems, please [let us know](#).