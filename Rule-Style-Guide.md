> This is a draft style guide proposal for ESLint rule documentation
> 
> Provide feedback here: https://github.com/eslint/eslint/issues/6465

# Rule Documentation Style Guide

Documentation for rules should follow this style guide, in addition to the [Markdown Style Guide](Markdown Style Guide).

A [example document](Example Rule Doc) is available to illustrate this guide.

## Target audience

TODO: some notes here about target audience

## Brevity

Enable readers to find and consume information quickly:

* Simple, concise, eloquent
* Don't _get to_ the point, _start_ with the point!
* Verbose text goes in Rationale section

### Example

Bad:

> The \<whatever> rule allows you to enforce \<something> ...

Good:

> Enforce \<something> ...

## Document Structure

Document headings:

    # Rule summary (rule-name)
    
    ## Overview
    
    ### Dependencies (automatically generated)
    
    ## Options
    
    ### Usage
    
    ### Compatibility (optional)
    
    ## Examples
    
    ### option (optional)
    
    #### modifier/filter (conditional)
    
    ### modifier/filter (conditional)
    
    ## Rationale
    
    ### Topic (optional)
    
    ## Recommendations

## Content Guidelines

Content for each of the headings above is described below...

### Rule summary (rule-name)

Opening heading should summarise the rule in less than 8 words, for example:

    # Quoting Style for Property Names (quote-props)

There should be no body text between this heading and the "Overview" heading.

### Overview (Dependencies)

Concise overview of rule goals:

* What it enforces or prevents, with link to Rationale section
* Default behaviour of rule (as a block quote)
* Summary of additional behaviours and modifiers (linked where possible)

Example (link anchors trimmed for clarity):

    ## Overview
    
    Enforce a quoting policy for property keys within object literal
    definitions. See [Rationale](#) for reasoning.
    
    > Default behaviour: All property keys must be quoted.
    
    There are four main behaviours ([always](#), [as-needed](#),
    [consistent](#) and [consistent-as-needed](#)), plus modifiers
    for specific scenarios such as [numeric](#) and [keyword](#) keys.

### dependencies

> This section automatically added during website build process. Deps include ESLint version, environment, etc.
> 
> Is there also a need to allow custom deps to be added for specific rules (e.g. allow a "Dependencies" section in the markdown and then add in the auto-generated info when published)?

### Options (Usage, Compatibility)

All options are listed in this section so the reader can see at-a-glance what's available to them. Don't introduce new options later in the docs (a common mistake is to introduce options mid-way through the Examples section).

Even if the rule has no custom options, this section is still mandatory; it will confirm to the reader that the rule has no custom options.

#### options overview

If the rule has no custom options:

    ## Options
    
    ```
    "your-rule-name": "<level>"
    ```

Example of rule with variadic options:

    ## Options

    ```
    "your-rule-name": "<level>"
    
    "your-rule-name": [ "<level>", "<behavior>" ]
    
    "your-rule-name": [ "<level>", "<behavior>", { "<modifier>": <value> } ]
    ```

Strings are `"double quoted"`. Variables are in `"<brackets>"`. Boolean and number values are not quoted.

Using words like `behavior` and `modifier` make following documentation easier to write and comprehend. Other common words applicable to rules include: `pattern`, `alias`, `list`, `exclusions`, etc. The word `level` should be used consistently across all patterns to depict the warning level option.

#### options list

Describe options in a nested bullet list, for example (links truncated for sake of clarity):

```
* **level:**
    * **`"off"`** _(default)_ - ignore violations
    * `"warn"` - violations generate warnings
    * `"error"` - violations generate errors (exit code 1)
* **behavior:**
    * [**`"foo"`**](#) _(default)_ - foo summary
    * `"bar"` - bar summary
* **modifier:** _applicable to `"foo"` behavior_
    * [`"baz"`](#) - if **`bool`** _(default)_ then ...; if ...
    * [`"qux"`](#):
        * `"value"` _(default)_ - summary
        * ...
```

Notes:

* Options and values are written in `code spans`, including `"quotes"` if applicable
    * Note: When mentioned in headings, they should be plain unquoted text
* Defaults are **bold**, followed by _(default)_, and hoisted to top of list block
* Link to related heading in Examples section
* Summaries should be as brief as possible
* Additional information can be provided in the Examples and/or Rationale sections

#### deprecated/changed options

Altered options (changed, deprecated, removed) appear in blockquote beneath the list, for example:

    > The `"old_option"` option is deprecated from ESLint v<version>,
    > use `"new_option"` instead.
    > 
    > <old syntax> ⟶ <new syntax>

#### options usage

Show how the options are used, and include link to configuration guide, for example:

    ### Usage
    
    This rule can be set at project, file and block level.
    Defaults (shown below) are used for any unspecified options.

    Project level - JSON object in an `.eslintrc` or `package.json` file:
    
    ```
    "your-rule-name": [ "off", "always", {
      "modifier": value,
      ...
    } ]
    ```
    
    File and block level - inline block comments containing the JSON
    object shown above:
    
    ```
    /* eslint <json> */
    ```
    
    See [Configuring Rules](../user-guide/configuring#configuring-rules)
    for more details.

> Active Discussion: [How should quotes/spaces be used](https://github.com/eslint/eslint/issues/6518)

Option-specific examples of block comments can be shown in the Examples section.

#### compatibility

If the rule is compatible with JSLint, JSHint, or JSCS, provide information in this section (otherwise, omit this section).

### Examples

Illustrate code patterns which are acceptable or unacceptable for various rule options.

For rules with no custom options, place code samples direly under the level 2 Examples heading, for example:

    ## Examples
    
    <optional intro text>
    
    <code fences>

Otherwise, each custom option gets its own level 3 or 4 heading, stating the option name, for example:

    ## Examples
    
    <optional intro text>
    
    ### <option-name>
    
    <keyword>: <summary>
    
    <optional description>
    
    <optional links to modifier/filter/etc options>
    
    <code fences>

Where:

* `<optional intro text>` - only if essential
* `<option-name>` - option/value from the [options list](#options-list); unquoted plain text
* `<keyword>` - option type, derived from [options overview](#options-overview) (example: `Behaviour`)
* `<summary>` - summarise option effect, usually copy-and-paste from [options list](#options-list)
* `<optional description>` - if beneficial, additional descriptive information
    * Consider if such information belongs in the Rationale section
* `<optional links>` - see [interlinking](#interlinking) for details
* `<code fences>` - illustrate effects of the rule

#### code fences

Illustrate acceptable and unacceptable patterns for a specific rule configuration.

    **Invalid** patterns for this rule:
    
    ```js
    /* eslint <json> */
    
    <code samples>
    ```
    
    **Valid** patterns for this rule:
    
    ```js
    /* eslint <json> */
    
    <code samples>
    ```

In most cases, two code fences will be required - valid and invalid. Sometimes only one is required, to show additional valid/invalid patterns, for example:

    Additional **Valid** patterns for this rule with the `<json>` modifier:
    
    ```js
    /* eslint <json> */
    
    <code samples>
    ```

##### captions

Captions, the text directly above a code fence, can contain _trigger words_ which cause additional styling to be applied on our website:

* `Valid` or `Correct` ⟶ Green background + "thumbs up" icon
* `Invalid` or `Incorrect` ⟶ Red background + "thumbs down" icon

Up to 3 code fences will be stylised by a caption with a trigger word. If you require more, either add additional captions as necessary, or merge samples in to fewer code fences (in which case use comments to clearly separate samples).

##### block comment

> Active Discussion: [How should quotes/spaces be used](https://github.com/eslint/eslint/issues/6518)

Reduce the options in the comment to those essential for the current example.

There should be a blank line between comment and code sample.

Example of **Incorrect** code fence pattern:

    ```
    /* eslint [ "some-rule", "always", {
      "unnecessary": "defaults",
      ...
    } ] */
    <code sample>
    ```

Example of **Correct** code fence pattern (default options removed, blank line after block comment):

    ```
    /* eslint [ "some-rule", "always" ] */
    
    <code sample>
    ```

##### code samples

Depict specific patterns for the rule options associated with the example. The reader should see a clear correlation between the invalid patterns and valid patterns (ideally use same code, but corrected for the valid pattern sample).

Avoid extraneous code - while it might make the sample look more realistic, it can obfuscate the patterns being illustrated.

#### modifier examples

For sake of brevity in this guide, we'll refer to main options (like `"always"`) as "behaviors", and options which modify them (like `"filters"`) as "modifiers". Depending on the nature of your rule, alternate words might be more applicable for your documentation - see [options overview](#options-overview) for examples.

##### modifier headings

The heading level depends on the specificity of the modifier:

* Level 3 - _multiple_ behaviours affected
* Level 4 - _single_ behaviour affected; modifier heading should be nested within that behaviors' heading

If the _modifier value_ is a boolean, it is safe to assume that the _default value_ has already been described by associated _behavior_ examples. In this case, so long as there are no existing headings based on the _modifier_ name, just use the modifier name:

    ### <modifier>
    
    ...

In cases where the heading is already in use, or where the modifier value can have more than two values, use the following heading pattern:

    ### <modifier>: <value>
    
    ...

If a modifier affects multiple behaviors, but in notably different ways, consider including the behavior name as part of the heading pattern:

    ### <behavior>, <modifier>: <value>

If something even more elaborate is required, just make sure you don't end up putting JSON objects in headings (they look ugly and are difficult to link to).

##### interlinking

Provide links to make it easy for readers to jump between behaviors and modifiers; this also makes it obvious which behaviors have modifiers, and which behaviors a specific modifier affects.

For example, a behavior might look like this (links trimmed for sake of clarity):

    ### <behavior>
    
    Behavior: <summary>
    
    Modifiers: [<modifier>](#), ...

Then the modifiers provide a link back, for example:

    ### <modifier>
    
    > Modifier for [`"<behavior>"`](#) and [`"<beehavior>"`](#) behaviors.

The use of a blockquote (`>`) helps to clearly differentiate a modifier example from a behavior example.

Use the language introduced in you [options summary](#options-summary) section to aid comprehension of the examples and links.

##### modifier options

Under the blockquote that links the modifier back to behaviours, it's useful to reiterate the possible values for the modifer; an ideal opportunity to provide more detailed information that you might have omitted from the [options list](#options-list) earlier for sake of brevity.

    * **<value>** _(default)_ - <summary>
    * <value> - <summary>
    * ...

Assuming the default option has already been explained in associated behavior examples, there's little point in describing it verbosely or providing additional examples for it.

### Rationale (Topic)

Describe the rationale behind the rule and its various options. Essentially, why was the rule made in the first place, and why does it have different options (if applicable). If there are multiple viewpoints to cover, use additional topic headings as necessary (but avoid nesting topics within topics).

    ## Rationale
    
    <descriptive text>
    
    ### <Topic>
    
    <descriptive text>
    
    ...

The rationale should set out different perspectives where possible, but avoid being opinionated. No rule is too important to turn off!

## Recommendations

Provide recommendations on:

* When to use or not use the rule (eg. ES6 specific rules should not be used for ES3/5 environments)
* Related rules (if applicable)
* Further reading (if applicable)