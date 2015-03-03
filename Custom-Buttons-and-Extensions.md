# Adding custom functionality into medium-editor
At its core, medium-editor wraps the native `document.execCommand` method to execute built-in browser rich text actions (ie bold, italic, underline, etc.)  Currently, each of these supported actions are represented by a button that can be displayed in the toolbar (via the `buttons` option passed as an array of strings)

## Overview

### What is an Extension?
**Extensions** are custom actions or commands that can be passed in via `extensions` option to medium-editor.  They can replace existing buttons if they share the same name, or can add additional custom functionality into the editor.  Extensions can be implemented in any way, and just provide a way to hook into medium-editor.  Extensions may or may not have a button in the toolbar.

### What is a Button?
**Buttons** are a specific type of extension which medium-editor uses to implement all of the built-in buttons that can be displayed in the toolbar.  The `DefaultButton` object implements the core methods of extensions, and also implements common logic shared between all of the medium-editor buttons (ie button clicks, executing actions, showing as inactive/active in the toolbar etc.)

## Extensions

### Methods

### Examples

## Buttons (DefaultButton object)

### Details

### Overriding

### Examples
