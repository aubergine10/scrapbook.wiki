> This is a ponder of alternate layout for rule docs

# `arrow-body-style` (rule)

> ### Brace pattern for arrow function bodies.
> :bookmark: `function`, `brace`, `brevity`, `consistency`, `etc...`  
> :link: [Dependencies](#dependencies) | [Options](#options) | [Recommendations](#recommendations) | [Examples](#examples)

## Overview

[Arrow functions](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions) have three syntactic forms for their function bodies. The `arrow-body-style` rule allows you to limit which forms can be used.

#### Block form

```js
() => { statements }
```

Like a normal function, statements in the function body are wrapped in curly braces. The braces can be on the same line or different lines (it makes no difference to this rule).

#### Expression form

```js
() => expression
```

If the function body is not wrapped in braces, and contains a single expression, the result of that expression will be implicitly returned (the `return` keyword is not required).

#### Literal form

```js
() => ({ key: val, ... })
```

To return an object literal, it _must_ be wrapped in parentheses (otherwise the compiler assumes you're using block form).

_Technically, this is a variant of the expression form, but for reasoning purposes it's easier to think of it as a separate form._

## Dependencies

> _This section would be automatically generated_

* ESLint version 1.8.0. or above
* [`"es6"` environment](http://eslint.org/docs/user-guide/configuring#specifying-environments)

## Options

```javascript
arrow-body-style: [ "level", "pattern", { "option": val } ]
```

* **level**:
  * **`"off"`** _(default)_ - ignore violations (doesn't affect exit code)
  * `"warn"` - violations generate warnings (doesn't affect exit code)
  * `"error"` - violations generate errors (exit code `1`)
* **pattern**:
  * [**`"as-needed"`**](#as-needed) _(default)_ - all forms allowed, but reject *block* if *expression* or *literal* form could be used instead
  * [`"always"`](#always) - mandate *block form*
  * [`"never"`](#never) - mandate *expression form*
* **option**, for use with `"as-needed"` pattern:
  * [`"allowLiteralForm"`](#allowliteralform) - if **`true`** _(default)_, allow *literal form*; if `false` object literals must use *block form*

> (example of param change) As of ESLint v3.0.0, the `"requireReturnForObjectLiteral"` option is deprecated, use the `"allowLiteralForm"` option instead:
> * `"requireReturnForObjectLiteral": true` ⟶ `"allowLiteralForm": false`
> * `"requireReturnForObjectLiteral": false` ⟶ `"allowLiteralForm": true`

#### Usage

Inline commenting, either line or block. No "quotes" around the rule name:

```javascript
// eslint arrow-body-style: [ "off", "as-needed", { "allowLiteralForm": true } ]

/* eslint arrow-body-style: [ "off", "as-needed", { "allowLiteralForm": true } ] */
```

JSON in an `.eslintrc` or `package.json` file:

```json
"arrow-body-style": [
  "off",
  "as-needed",
  { "allowLiteralForm": true }
],
```

See [Configuring Rules](http://eslint.org/docs/user-guide/configuring#configuring-rules) for further details.

## Limitations

> Optional section to describe any limitations of the rule

## Recommendations

> Optional section to suggest when to use / not use this rule, also which options to use for specific project goals.

## Examples

The following code samples show what is deemed **correct** or **incorrect** for each rule option.

### `"as-needed"`

This is a default option for this rule. It allows all forms, but will reject _block_ form in cases where an _expression_ or _literal_ form can be used.

**Invalid** patterns for `"as-needed"`:

```js
// eslint arrow-body-style: ["error", "as-needed"]

let foo = () => {
  return 0;
};
let foo = (bar) => {
  return bar + 1;
}
let foo = () => {
  return { foo: 'bar' };
};
```

**Valid** patterns for `"as-needed"`:

```js
// eslint arrow-body-style: ["error", "as-needed"]

let foo = () => 0;
let foo = (retv, name) => {
  retv[name] = true;
  return retv;
};
let foo = () => ({ foo: 'bar' });
let foo = () => { bar(); };
let foo = () => {};
let foo = () => { /* do nothing */ };
let foo = () => {
    // do nothing.
};
let foo = () => ({ bar: 0 });
```

#### `"allowLiteralForm"`

> This option is only applicable if the **`"as-needed"`** option is being used.

Can _literal_ form be used?

Option values:

* `true` _(default)_ - allow _literal_ form, see [`"as-needed"`](#as-needed) section above.
* `false` - deny _literal_ form, see patterns below...

**Invalid** patterns for `"allowLiteralForm": false`:

```js
// eslint arrow-body-style: ["error", "as-needed", { "allowLiteralForm": false }]

let foo = () => ({});
let foo = () => ({ bar: 0 });
```

**Valid** patterns for `"allowLiteralForm": false`:

```js
// eslint arrow-body-style: ["error", "as-needed", { "allowLiteralForm": false }]

let foo = () => {}; // empty block
let foo = () => { return { bar: 0 }; };
```

### `"always"`

Mandate _block_ form.

**Invalid** patterns for `"always"`:

```js
// eslint arrow-body-style: ["error", "always"]

let foo = () => 0;
let foo = bar => bar + 1;
let foo = () => ({foo: 'bar'});
```

**Valid** patterns for `"always"`:

```js
// eslint arrow-body-style: ["error", "always"]

let foo = (bar) => {
  return bar + 1;
};
let foo = () => {
  return { foo: 'bar' };
}
let foo = (retv, name) => {
  retv[name] = true;
  return retv;
};
```

### `"never"`

Mandate _expression_ or _literal_ form.

**Invalid** patterns for `"never"`:

```js
// eslint arrow-body-style: ["error", "never"]

let foo = () => {
    return 0;
};
let foo = (retv, name) => {
    retv[name] = true;
    return retv;
};
```

**Valid** patterns for `"never"`:

```js
// eslint arrow-body-style: ["error", "never"]

let foo = () => 0;
let foo = () => ({ foo: 0 });
```

## Further Reading

> This section should contain further reading about the _patterns_, as a bullet list.  
> 
> Language feature references (eg. links to MDN page about the feature) should be put in the Overview section.

## Related Rules

> Bullet list of related rules. Ultimately this section would be replaced by tags feature (see top of page for mockup)