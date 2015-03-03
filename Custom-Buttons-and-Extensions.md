# Adding custom functionality into medium-editor
At its core, medium-editor wraps the native [document.execCommand](https://developer.mozilla.org/en-US/docs/Web/API/document/execCommand) method to execute built-in browser rich text actions (ie bold, italic, underline, etc.)  Currently, each of these supported actions are represented by a button that can be displayed in the toolbar (via the `buttons` option passed as an array of strings)

# Overview

## What is an Extension?
**Extensions** are custom actions or commands that can be passed in via `extensions` option to medium-editor.  They can replace existing buttons if they share the same name, or can add additional custom functionality into the editor.  Extensions can be implemented in any way, and just provide a way to hook into medium-editor.  Extensions may or may not have a button in the toolbar.

## What is a Button?
**Buttons** are a specific type of extension which medium-editor uses to implement all of the built-in buttons that can be displayed in the toolbar.  The `DefaultButton` object implements the core methods of extensions, and also implements common logic shared between all of the medium-editor buttons (ie button clicks, executing actions, showing as inactive/active in the toolbar etc.)

# Extensions

Both **extensions** and **buttons** should be passed into medium-editor at creation time via the `extensions` option:

```javascript
var MyExtension = function () {}

var editor = new MediumEditor('.editor', {
    buttons: ['bold', 'italic', 'underline', 'myextension'],
    extensions: { 'myextension': new MyExtension() }
});
```
This passed an instance of `MyExtension` into medium-editor.  By putting `'myextension'` in the list of buttons, medium-editor will attempt to retrieve a button from the extension to place in the toolbar.

## Extension Properties

### `.base` & `.parent`
The `.base` property of an extension can automatically be set to a reference of the current instance of medium-editor.  This will happen when the medium-editor instance in instantiated, as long as the `.parent` property of the extension is set to `true`.

```javascript
var MyExtension = function () {
    this.parent = true;
}

var myEx = new MyExtension();

var editor = new MediumEditor('.editor', {
    buttons: ['bold', 'italic', 'underline', 'myextension'],
    extensions: { 'myextension': myEx }
});

myEx.base === editor // true
```

***
### `.name`
The name of the extension.  If not set manually, this will automatically be set to the `key` passed into the `extensions` option object (in the previous example, the name would be `myextension`).

This name an be used to retrieve the extension out of medium-editor via the `getExtensionByName()` method.

```javascript
var MyExtension = function () {}

var myEx = new MyExtension();

var editor = new MediumEditor('.editor', {
    buttons: ['bold', 'italic', 'underline', 'myextension'],
    extensions: { 'myextension': myEx }
});

editor.getExtensionByName(`myextension`) === myEx //true
```

## Methods

### `.init(instance)`
If defined, medium-editor will call this method while it initializes its list of buttons and extensions.  This will give the extension an opportunity to initialize itself before any other methods are called on the extension.

**Arguments:**

**_instance_**: A reference to the current instance of `MediumEditor`.  If using the `.parent` property, `.base` will already be set to the `MediumEditor` instance, so this argument may not be needed.

***
### `.deactivate()`

***
### `.getButton(instance)`

***
### `.isActive()`

***
### `.setInactive()`

***
### `.setActive()`

***
### `.checkState()`

***
### `.isAlreadyApplied(node)`

***
### `.queryCommandState()`

***
### `.onHide()`

# Buttons (DefaultButton object)

## Details

`MediumEditor.statics.DefaultButton`

## Options

### `name`

***
### `action`

***
### `aria`

***
### `tagNames`

***
### `style`

***
### `useQueryState`

***
### `contentDefault`

***
### `contentFA`

## Custom Buttons

### `.handleClick(event)`

***
### `.createButton()`

***
### `.isAlreadyApplied(node)`

## Examples