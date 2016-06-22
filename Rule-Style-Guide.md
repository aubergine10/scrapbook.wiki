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

```
# Rule summary (rule-name)

## Overview

## Options

### Usage

### Compatibility (optional)

## Examples

### option

#### option which is specific to only one other option

### option

## Rationale

### Topics (optional)

## Recommendations
```

## Content Guidelines

The following sections describe the content requirements for each of the heading shown above.

### Rule summary (rule-name)

The opening heading should summarise the rule in less than 8 words, for example:

```
# Quoting Style for Property Names (quote-props)
```

### Overview

Introduce rule features to the reader as concisely as possible:

* What the rule enforces or prevents, with link to Rationale section
* Default behaviour of rule (as a block quote)
* Summary of additional behaviours and modifiers (linked where possible)

Example (link anchors trimmed for clarity):

```
## Overview

Enforce a quoting policy for property keys within object literal
definitions. See [Rationale](#) for reasoning.

> Default behaviour: All property keys must be quoted.

There are four main behaviours ([always](#), [as-needed](#),
[consistent](#) and [consistent-as-needed](#)), plus modifiers
for specific scenarios such as [numeric](#) and [keyword](#) keys.
```

## Options (and Usage)

Summarize available option syntax patterns, for example:

    ## Options

    ```
    "your-rule-name": "<level>", "<behavior>"
    
    "your-rule-name": [ "<level>", "<behavior>", { "<modifier>": <value> } ]
    ```

This clarifies how options should be defined and simplifies option description (because you don't need to describe in words where an option appears).