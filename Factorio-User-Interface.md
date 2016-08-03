## Overview

FUI simplifies creating, updating and interacting with user interfaces in Factorio. To do this, it uses the following concepts:

* [FUI](FUI) - a HAML-inspired GUI markup language
  * Simplifies UI design
  * Extensible component library (see below)
* [FSS](FSS) - like CSS, but for FUI
* [fQuery](fQuery) - like jQuery, but for FUI

## UI Components

Note: See [Component Syntax](Component Syntax) for a summary of syntax options.

Layout:

* [`window`](window) - (TODO)
* [`frame`](frame) - layout container with caption
* [`flow`](flow) - layout container
* [`tabBar`](tabBar) & [`tab`](tabBar#tab) - tabbed panels or radio buttons

Content:

* [`label`](label) - text label
* [`image`](image) - image
* [`progress`](progress) - progress bar

Inputs:

* [`check`](check) - check box
* [`radio`](radio) - radio button
* [`textbox`](textbox) - text input
* [`button`](button) - button (with text or icon)