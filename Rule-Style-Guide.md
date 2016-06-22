# Rule Documentation Style Guide

Documentation for rules must follow this style guide, in addition to the [Markdown Style Guide](Markdown Style Guide).

## Target audience

TODO: some notes here about target audience

## Brevity

With so many rules, it's important to enable users to consume pertinent information as quickly as possible:

* Simple, concise, eloquent
* Don't _get to_ the point, _start_ with the point!
* Verbose text goes in Rationale section

### Example

Bad:

> The <whatever> rule allows you to enforce <something>

Good:

> Enforce <something>

## Document Structure

The basic heading template for rule documentation is as follows:

    # Rule summary (rule-name)
    
    ## Overview
    
    ## Options
    
    ### Usage
    
    ### Compatibility (optional)
    
    ## Examples
    
    ### option (optional)
    
    #### modifier (conditional)
    
    ### modifier (conditional)
    
    ## Rationale
    
    ### Topic (optional)
    
    ## Recommendations

## Content Guidelines

The following sections describe the content requirements for each of the heading shown above.

### Rule summary (rule-name)

The opening heading should summarise the rule in less than 8 words, for example:

    # Quoting Style for Property Names (quote-props)

There should be no body text between this heading and the "Overview" heading.

### Overview

Introduce rule features to the reader as concisely as possible:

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

### Options (and Usage)

Even if the rule has no custom options, this section is still mandatory - because it will confirm to the reader that the rule has no special options.

All options _must_ be listed in this section so the reader can see at-a-glance what's available to them.

#### Pattern(s) summary

If the rule has no special options:

    ## Options
    
    ```
    "your-rule-name": "<level>"
    ```

Strings must always be `"double quoted"`. Changeable parts of the pattern should be in `"<brackets>"`. Boolean and number values should not be quoted.

Example of rule with variadic options patterns:

    ## Options

    ```
    "your-rule-name": "<level>", "<behavior>"
    
    "your-rule-name": [ "<level>", "<behavior>", { "<modifier>": <value> } ]
    ```

Using words like `behavior` and `modifier` make subsequent documentation much easier to comprehend. Other common words applicable to rules include: `pattern`, `alias`, `list`, `exclusions`, etc. The word `level` should be used consistently across all patterns to depict the warning level option.

#### Values summary

A nested bullet list then describes each of the options, for example:

```
* **level:**
    * **`"off"`** _(default)_ - ignore violations
    * `"warn"` - violations generate warnings
    * `"error"` - violations generate errors (exit code 1)
* **behavior:**
    * [**`"foo"`**](#) _(default)_ - foo summary
    * `"bar"` - bar summary
* **modifier:** _applicable to `"foo"` behavior_
    * [`"baz"`](#) - if **`bool`** _(default)_ then ...; if `bool` then ...
    * [`"qux"`](#):
        * `"value"` _(default)_ - summary
        * ...
```

Options and values should always be written in `code spans`, including `"quotes"` if applicable, except when they appear in headings. In headings they should just be plain unquoted text.

Default values should always be hoisted to the top of the list. Default options should be in **bold** text. Italic _(Default)_ text should appear immediately after any default option or value.

Where possible, options and/or values should be linked to headings in the Examples section of the document.

Summaries should be as brief as possible, with most pertinent information at the start of the sentence. Links within option/value summaries should be used avoided where possible.

More detailed information about options and values can be provided in the Examples and/or Rationale sections.

#### Usage

State where the options can be used and give examples. Include a link to the configuration guide.

Example:

    ### Usage
    
    This rule can be enabled/disabled at project, file and block level.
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
    /* <json> */
    ```
    
    See [Configuring Rules](../user-guide/configuring#configuring-rules)
    for more details.

Specific examples of inline comments can be shown in the Examples section.