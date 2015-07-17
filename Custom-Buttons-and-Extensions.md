# Extensions (v5.0.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

  - [What is an Extension?](#what-is-an-extension)
      - [Examples of functionality that are implemented via built-in extensions:](#examples-of-functionality-that-are-implemented-via-built-in-extensions)
      - [Examples of custom built external extensions:](#examples-of-custom-built-external-extensions)
  - [What is a Button?](#what-is-a-button)
      - [All of the built-in MediumEditor buttons are just Button Extensions with different [configuration](https://github.com/yabwe/medium-editor/blob/master/src/js/defaults/buttons.js):](#all-of-the-built-in-mediumeditor-buttons-are-just-button-extensions-with-different-configurationhttpsgithubcomyabwemedium-editorblobmastersrcjsdefaultsbuttonsjs)
      - [Examples of custom built external buttons:](#examples-of-custom-built-external-buttons)
  - [What is a Form Extension?](#what-is-a-form-extension)
      - [Built-in Form Extensions](#built-in-form-extensions)
- [Extensions](#extensions)
  - [Example: DisableContextMenuExtension](#example-disablecontextmenuextension)
    - [Define the Extension](#define-the-extension)
    - [Attaching To Context Menu Event](#attaching-to-context-menu-event)
    - [Adding Functionality](#adding-functionality)
    - [Leveraging Custom Event Listeners](#leveraging-custom-event-listeners)
  - [Extension Interface](#extension-interface)
    - [`name` _(string)_](#name-_string_)
    - [`init()`](#init)
    - [`checkState(node)`](#checkstatenode)
    - [`destroy()`](#destroy)
    - [`queryCommandState()`](#querycommandstate)
    - [`isActive()`](#isactive)
    - [`isAlreadyApplied(node)`](#isalreadyappliednode)
    - [`setActive()`](#setactive)
    - [`setInactive()`](#setinactive)
  - [Extension Helpers](#extension-helpers)
    - [`base` _(MediumEditor)_](#base-_mediumeditor_)
    - [`window` _(Window)_](#window-_window_)
    - [`document` _(Document)_](#document-_document_)
    - [`getEditorElements()`](#geteditorelements)
    - [`getEditorId()`](#geteditorid)
    - [`getEditorOption(option)`](#geteditoroptionoption)
  - [Extension Proxy Methods](#extension-proxy-methods)
    - [`execAction(action, opts)`](#execactionaction-opts)
    - [`on(target, event, listener, useCapture)`](#ontarget-event-listener-usecapture)
    - [`off(target, event, listener, useCapture)`](#offtarget-event-listener-usecapture)
    - [`subscribe(name, listener)`](#subscribename-listener)
    - [`trigger(name, data, editable)`](#triggername-data-editable)
- [Buttons](#buttons)
  - [Example: HighlighterButton](#example-highlighterbutton)
  - [Define the Extension](#define-the-extension-1)
  - [Create and Display a Button](#create-and-display-a-button)
  - [Improve Appearance](#improve-appearance)
  - [Handle Button Click](#handle-button-click)
  - [Respond to Selection](#respond-to-selection)
  - [Leverage Existing Button Code](#leverage-existing-button-code)
  - [Button Interface](#button-interface)
    - [`getButton()`](#getbutton)
  - [Button Extension API](#button-extension-api)
    - [`action` _(string)_](#action-_string_)
    - [`aria` _(string)_](#aria-_string_)
    - [`tagNames` _(Array)_](#tagnames-_array_)
    - [`style` _(Object)_](#style-_object_)
    - [`useQueryState` _(boolean)_](#usequerystate-_boolean_)
    - [`contentDefault` _(string)_](#contentdefault-_string_)
    - [`contentFA` _(string)_](#contentfa-_string_)
    - [`classList` _(Array)_](#classlist-_array_)
    - [`attrs` _(Object)_](#attrs-_object_)
    - [`handleClick(event)` _(function)_](#handleclickevent-_function_)
- [Form Buttons](#form-buttons)
  - [Example: Anchor](#example-anchor)
  - [From Extension API](#from-extension-api)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## What is an Extension?

**Extensions** are custom actions or commands that can be passed in via the `extensions` option to medium-editor.  They can replace existing buttons if they share the same name, or can add additional custom functionality into the editor.  Extensions can be implemented in any way, and just provide a way to hook into medium-editor.  New extensions can be created by extending the exposed `MediumEditor.Extension` object via `MediumEditor.Extension.extend()`.


#### Examples of functionality that are implemented via built-in extensions:
* [The MediumEditor Toolbar](https://github.com/yabwe/medium-editor/blob/toolbar-extension/src/js/extensions/toolbar.js)
  * The entire toolbar which contains all of the MediumEditor buttons is implemented as an extension!
* [Auto-Link Detection](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/auto-link.js)
  * Automatically detecting when a url has been added and converting it into an anchor tag
* [Anchor Preview Tooltip](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/anchor-preview.js)
  * When a user hovers over a link a tooltip is displayed showing the href of the anchor tag
* [Image Drag & Drop](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/image-dragging.js)
  * Allows users to drag and drop images into the editor
* [Keyboard Commands](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/keyboard-commands.js)
  * Mapping keyboard shortcuts to various commands
* [Placeholder Text](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/placeholder.js)
  * Shows placeholder text when the editor is empty
* [Paste Handling](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/paste.js)
  * Handles filtering and modifying text that is pasted into the editor

#### Examples of custom built external extensions:
* [MediumEditor markdown](https://github.com/IonicaBizau/medium-editor-markdown)
  * A Medium Editor extension to add markdown support.
* [MediumEditor Insert Plugin](https://github.com/orthes/medium-editor-insert-plugin)
  * Enables users to insert into the editor various types of content like images or embeds.


## What is a Button?
**Buttons** are a specific type of Extension which have a contract with the MediumEditor toolbar.  Buttons have specific lifecycle methods that MediumEditor and the toolbar use to interact with these specific types of Extensions.  These contract create easy hooks, allowing custom buttons to:
* Display an element in the toolbar _(ie a clickable button/link)_
* Execute an action on the editor text when clicked _(ie bold, underline, blockquote, etc.)_
* Update the appearance of the element based on the user selection _(ie the bold button looks 'active' if the selected text is already bold, 'inactive' if the text is not bold)_

#### All of the built-in MediumEditor buttons are just Button Extensions with different [configuration](https://github.com/yabwe/medium-editor/blob/master/src/js/defaults/buttons.js):
* bold, italic, underline, strikethrough
* subscript, superscript
* image
* quote, pre
* orderedlist, unorderedlist
* indent, outdent
* justifyLeft, justifyCenter, justifyRight, justifyFull
* h1, h2, h3, h4, h5, h6
* removeFormat

#### Examples of custom built external buttons:
* [MediumEditor tables](https://github.com/yabwe/medium-editor-tables)
  * Extension to add a table button/behavior to MediumEditor
* [MediumEditor Custom HTML](https://github.com/jillix/medium-editor-custom-html)
  * An extension that inserts custom HTML using a new button in the Medium Editor toolbar
* [MediumButton](https://github.com/arcs-/MediumButton)
  * Extends your Medium Editor with the possibility add buttons.


## What is a Form Extension?
**Form Extensions** are a specific type of Button Extension which collect input from the user via the toolbar.  Form Extensions extend from Button, and thus inherit all of the lifecycle methods of a Button.  In addition, Form Extensions have some additional methods exposed to interact with MediumEditor and provide some common functionality.

#### Built-in Form Extensions
* [Anchor Button](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/anchor.js)
  * The `'anchor'` Button is actually a form extension, which when clicked, prompts the the user for a url (as well as some optional checkboxes) via a control in the toolbar and converts the selected text into a link.  If the selection is already a link, clicking the button unwraps text within the anchor tag.
* [FontSize Button (beta)](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/fontsize.js)
  * The `'fontsize'` Button is a form extension, which when clicked, allows the user to modify the size of the existing text via a control in the toolbar.


# Extensions

## Example: DisableContextMenuExtension

You can find a demo of this example in the source code via [extension-example.html](https://github.com/yabwe/medium-editor/blob/master/demo/extension-example.html).

To interact with the demo, load the page from your fork in a browser via: 

`file://[Medium Editor Source Root]/demo/extension-example.html`

### Define the Extension

As a simple example, let's create an extension that disables the context menu from appearing when the user right-clicks on the editor.

Defining this extension is as simple as calling `MediumEditor.Extension.extend()` and passing in the methods/properties we want to override.

```js
var DisableContextMenuExtension = MediumEditor.Extension.extend({
  name: 'disable-context-menu'
});
```

We now have an extension named `'disable-context-menu'` which we can pass into MediumEditor like this:

```js
var editor = new MediumEditor('.editable', {
  extensions: {
    'disable-context-menu': new DisableContextMenuExtension()
  }
});
```

### Attaching To Context Menu Event

To make the extension actually do something, we'll want to attach to the `contextmenu` event on all **elements** of the editor.  We can set this up by implementing the `init()` method, which is called on every Extension during setup of MediumEditor:

```js
var DisableContextMenuExtension = MediumEditor.Extension.extend({
  name: 'disable-context-menu',

  init: function () {
    this.getEditorElements().forEach(function (element) {
      this.base.on(element, 'contextmenu', this.handleContextmenu.bind(this));
    }, this);
  },

  handleContextmenu: function (event) { }
});
```

Here, we're leveraging some of the helpers that are available to all Extensions.

* We're using `this.getEditorElements()`, which is a helper function to give us an array containing all **elements** maintained by this editor.
* We're using `this.base`, which is a reference to the MediumEditor instance.
* We're using `this.base.on()`, which is a [method of MediumEditor](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#ontarget-event-listener-usecapture) for attaching to DOM Events. Using this method ensures our event handlers will be detached when MediumEditor is destroyed.

**NOTE:**

* There are a few helper methods that allow us to make calls directly into the MediumEditor instance without having to reference `this.base`. One of them is a reference to the `on()` method, so instead of the above code we can just use `this.on(element, 'contextmenu', this.handleContextmenu.bind(this))` which is what we'll use in the rest of the example.

### Adding Functionality

So, the last piece we need is to handle the `contextmenu` event and prevent the default action:

```js
var DisableContextMenuExtension = MediumEditor.Extension.extend({
  name: 'disable-context-menu',

  init: function () {
    this.getEditorElements().forEach(function (element) {
      this.base.on(element, 'contextmenu', this.handleContextmenu.bind(this));
    }, this);
  },

  handleContextmenu: function (event) {
    event.preventDefault();
  }
});
```

Now we have a working extension which prevents the context menu from showing up for any of the **elements**.  Let's add some more functionality to allow for toggling this feature on and off.

### Leveraging Custom Event Listeners

Let's say we wanted to support toggling on/off the disable-context-menu extension, for a specific **element**, whenever the user presses ESCAPE.  To do this, we'll need to add 2 pieces of functionality:

1. Listen to the `keydown` event on each **element**. For this, we can leverage the built-in [`editableKeyDown` custom event](https://github.com/yabwe/medium-editor/wiki/Custom-Events#editablekeydown).  This allows us to use the 2nd argument of custom event listeners (the active editor **element**) to toggle on/off a `data-allow-context-menu` attribute on the **element**.

2. When the `contextmenu` event fires, we only want to prevent the context menu from appearing if the `data-allow-context-menu` attribute is not present.

```js
var DisableContextMenuExtension = MediumEditor.Extension.extend({
  name: 'disable-context-menu',

  init: function () {
    this.getEditorElements().forEach(function (element) {
      this.on(element, 'contextmenu', this.handleContextmenu.bind(this));
    }, this);
    this.subscribe('editableKeydown', this.handleKeydown.bind(this));
  },

  handleContextmenu: function (event) {
    if (!event.currentTarget.getAttribute('data-allow-context-menu')) {
      event.preventDefault();
    }
  },

  handleKeydown: function (event, editable) {
    // If the user hits escape, toggle the data-allow-context-menu attribute
    if (MediumEditor.util.isKey(event, MediumEditor.util.keyCode.ESCAPE)) {
      if (editable.hasAttribute('data-allow-context-menu')) {
        editable.removeAttribute('data-allow-context-menu');
      } else {
        editable.setAttribute('data-allow-context-menu', true);
      }
    }
  }
});
```

**NOTE:**

For events like `keydown`, we could always use `currentTarget` and not need to use the reference to the editable element (like how we use the `currentTarget` when handling the `contextmenu` event).  However, there may be times when we want to trigger one of these events manually, and this allows us to specify exactly which editable element we want to trigger the event for.  It's also a handy standardization for events which are more complicated, like the custom `focus` and `blur` events.

***
## Extension Interface

The following are properties and method that MediumEditor will attempt to use / call to interact with the extension internally.

### `name` _(string)_

The name to identify the extension by.  This is used for calls to [`MediumEditor.getExtensionByName(name)`](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#getextensionbynamename) to retrieve the extension.  If not defined, this will be set to whatever identifier was used when passing the extension into MediumEditor via the `extensions` option.

```javascript
var MyExtension = MediumEditor.Extension.extend({
  name: 'myextension'
});

var myExt = new MyExtension();

var editor = new MediumEditor('.editor', {
  extensions: {
    'myextension': myExt
  }
});

editor.getExtensionByName(`myextension`) === myExt //true
```

***
### `init()`

Called by MediumEditor during initialization.  The `.base` property will already have been set to current instance of MediumEditor when this is called. All helper methods will exist as well.

See the [code above](#attaching-to-click) for an example of implementing the `init()` method.

***
### `checkState(node)`

If implemented, this method will be called one or more times after the state of the editor & toolbar are updated. When the state is updated, the editor does the following:

1. Find the parent node containing the current selection
2. Call `checkState(node)` on each extension, passing the node as an argument
3. Get the parent node of the previous node
4. Repeat steps #2 and #3 until we move outside the parent contenteditable

**Arguments**

1. _**node** (`Node`)_:

  * Current node, within the ancestors of the selection, that is being checked whenever a selection change occurred.

Here's an example of an extension that will add/remove a class to editor elements depending on whether or the current selection is within an element with a custom data attribute:

```javascript
var EditedExtension = MediumEditor.Extension.extend({
  name: 'edited',
  checkState: function (node) {
    // checkState is called multiple times for each selection change
    // so only store a value if the attribute was found
    if (!this.foundAttribute && node.getAttribute('data-edited')) {
      this.foundAttribute = true;
    }

    // Once we've moved up the ancestors to the container element
    // we know we're done iterating up and can add/remove the css class
    if (MediumEditor.util.isMediumEditorElement(node)) {
      if (this.foundAttribute) {
        node.classList.add('edited-text');
      } else {
        node.classList.remove('edited-text');
      }
      // Make sure the property is not persisted for the next time
      // selection is updated
      delete this.foundAttribute;
    }
  }
});

var editedExt = new EditedExtension();

var editor = new MediumEditor('.editor', {
  extensions: {
    'edited': editedExt
  }
});
```

***
### `destroy()`

If implemented, this method will be called whenever the MediumEditor is being destroyed (via a call to [`MediumEditor.destroy()](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#destroy)).

This gives the extensions the chance to remove any created html, custom event handlers or execute any other cleanup tasks that should be performed.

***
### `queryCommandState()`

If implemented, this method will be called once on each extension when the state of the editor/toolbar is being updated.

If this method returns a non-null value, the extension will be ignored as the code climbs the dom tree.

If this method returns `true`, and the `setActive()` method is defined on the extension, the `setActive()` method will be called by MediumEditor.

**Returns:** `boolean` OR `null`

***
### `isActive()`

If implemented, this method will be called from MediumEditor to determine whether the button has already been set as 'active'. 

If it returns `true`, this extension/button will be skipped for checking its active state as MediumEditor responds to the change in selection.

If it returns `false`, `isAlreadyApplied()` will still be passed each ancestor element as the MediumEditor code climbs the DOM hierarchy to respond to the change in selection.


**Returns:** `boolean`

***
### `isAlreadyApplied(node)`

If implemented, this method is similar to `checkState()` in that it will be called repeatedly as MediumEditor moves up the DOM to update the editor & toolbar after a state change.

**NOTE:**

* This method will NOT be called if `checkState()` has been implemented. 
* This method will NOT be called if `queryCommandState()` is implemented and returns a non-null value when called.

**Arguments**

1. _**node** (`Node`)_:

  * Node to check for whether the current extension has already been applied.

**Returns:** `boolean`

***
### `setActive()`

If implemented, this method is called when MediumEditor knows that this extension is currently enabled.

Currently, this method is called when updating the editor & toolbar, and if `queryCommandState()` or `isAlreadyApplied(node)` return true when called.

***
### `setInactive()`

If implemented, this method is called when MediumEditor knows that this extension has not been applied to the current selection. Curently, this is called at the beginning of each state change for the editor & toolbar. 

After calling this, MediumEditor will attempt to update the extension, either via `checkState()` or the combination of `queryCommandState()`, `isAlreadyApplied(node)`, `isActive()`, and `setActive()`

## Extension Helpers

The following are helpers that are either set by MediumEditor during initialization, or are helper methods which either route calls to the MediumEditor instance or provide common functionality for all extensions.

### `base` _(MediumEditor)_

A reference to the instance of MediumEditor that this extension is part of.

For example, if you wanted to save the current selection within MediumEditor to be used later, you could call the following within your extension:

```javascript
this.base.saveSelection();
```

***
### `window` _(Window)_

A reference to the content window to be used by this instance of MediumEditor.  This maps to the value of the [`contentWindow`](https://github.com/yabwe/medium-editor/wiki/Options#contentwindow) option that is passed into MediumEditor.

For example, if you wanted to get the width of the window that contains this instance of MediumEditor, you could call the following within your extension:

```javascript
var windowWidth = this.window.innerWidth;
```

***
### `document` _(Document)_

A reference to the owner document to be used by this instance of MediumEditor.  This maps to the value of the [`ownerDocument`](https://github.com/yabwe/medium-editor/wiki/Options#ownerdocument) option that is passed into MediumEditor.

For example, to create an element in the current document corresponding to this instance of MediumEditor, you would call the following within your extension:

```javascript
var button = this.document.createElement('button');
```

***
### `getEditorElements()`

Returns a reference to the array of **elements** monitored by this instance of MediumEditor.

**Returns:** `Array` of `HTMLElement`s

For example, the following is the destroy method of the Placeholder Extension, which removes an attribute from all editor **elements**:

```javascript
Placeholder = Extension.extend({
  // ...
  destroy: function () {
    this.getEditorElements().forEach(function (el) {
      if (el.getAttribute('data-placeholder') === this.text) {
        el.removeAttribute('data-placeholder');
      }
    }, this);
  },
  // ...
});
```

***
### `getEditorId()`

Returns the unique identifier for this instance of MediumEditor

**Returns:** `Number`

For example, the following is an excerpt from the `createToolbar()` method of the Toolbar extension, which creates the toolbar element and gives it a unique id tied to the editor's unique id:

```javascript
Placeholder = Extension.extend({
  // ...
  createToolbar: function () {
    var toolbar = this.document.createElement('div');

    toolbar.id = 'medium-editor-toolbar-' + this.getEditorId();
    toolbar.className = 'medium-editor-toolbar';

    // ...

    return toolbar;
  },
  // ...
});
```

***
### `getEditorOption(option)`

Returns the value of a specific option used to initialize the MediumEditor object.

**Arguments**

1. _**option** ('String')_

  * Name of the MediumEditor option to retrieve.

**Returns:** Value of the MediumEditor option

For example, the following is an excerpt from the `getTemplate()` method of the Anchor extension, which checks the [`buttonLabels`](https://github.com/yabwe/medium-editor/wiki/Options#buttonlabels) option MediumEditor to decide the appearance of the 'save' button in the form:

```javascript
AnchorForm = FormExtension.extend({
  // ...
  getTemplate: function () {
    var template = [
      '<input type="text" class="medium-editor-toolbar-input" placeholder="', this.placeholderText, '">'
    ];

    template.push(
      '<a href="#" class="medium-editor-toolbar-save">',
      this.getEditorOption('buttonLabels') === 'fontawesome' ? '<i class="fa fa-check"></i>' : this.formSaveLabel,
      '</a>'
    );

    // ...
  },
  // ...
});
```

## Extension Proxy Methods

* These are methods that are just proxied calls into existing MediumEditor functions:

### `execAction(action, opts)`

Calls [`MediumEditor.execAction(action, opts)`](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#execactionaction-opts)

For example, the Button Extension will - by default - call `execAction()` each time a button is clicked, to trigger a command:

```javascript
Button = Extension.extend({
  // ...
  handleClick: function (event) {
    event.preventDefault();
    event.stopPropagation();

    var action = this.getAction(); // 'bold', 'italic', etc.

    if (action) {
      this.execAction(action);
    }
  },
  // ...
});
```

### `on(target, event, listener, useCapture)`

Calls [`MediumEditor.on(target, event, listener, useCapture)`](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#ontarget-event-listener-usecapture)

This allows extensions to easily attach event handlers to the DOM which will automatically be detached when MediumEditor is destroyed.

For example, when the Anchor Preview Extension detects a `mouseover` event for a link, it will attach to the `mouseout` event for the same link so it can hide the anchor preview:

```javascript
AnchorPreview = Extension.extend({
  // ...
  handleEditableMouseover: function (event) {
    // ...
    this.instanceHandleAnchorMouseout = this.handleAnchorMouseout.bind(this);
    this.on(this.anchorToPreview, 'mouseout', this.instanceHandleAnchorMouseout);
    // ...
  },
  // ...
});
```

### `off(target, event, listener, useCapture)`

Calls [`MediumEditor.off(target, event, listener, useCapture)`](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#offtarget-event-listener-usecapture)

To compliment the above example for `on(target, event, listener, useCapture)`, when the Anchor Preview Extension detects a `mouseout` event for a link, it will detach the the event handler for `mouseout` until the next time the mouse hovers over the link:

```javascript
AnchorPreview = Extension.extend({
  // ...
  handleAnchorMouseout: function () {
    this.anchorToPreview = null;
    this.off(this.activeAnchor, 'mouseout', this.instanceHandleAnchorMouseout);
    this.instanceHandleAnchorMouseout = null;
  },
  // ...
});
```

### `subscribe(name, listener)`

Calls [`MediumEditor.subscribe(name, listener)`](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#subscribename-listener)

For example, the Keyboard Commands Extension will subscribe to the `editableKeydown` custom event during `init()`, to monitor when keys are pressed while any of the editor **elements** are focused:

```javascript
KeyboardCommands = Extension.extend({
  // ...
  init: function () {
    Extension.prototype.init.apply(this, arguments);

    this.subscribe('editableKeydown', this.handleKeydown.bind(this));
    // ...
  },
  // ...
});
```

### `trigger(name, data, editable)`

Calls [`MediumEditor.trigger(name, data, editable)`](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API#triggername-data-editable)

For example, the Toolbar Extension triggers the `hideToolbar` custom event whenever the toolbar is being hidden:

```javascript
Toolbar = Extension.extend({
  // ...
  hideToolbar: function () {
    if (this.isDisplayed()) {
      this.getToolbarElement().classList.remove('medium-editor-toolbar-active');
      this.trigger('hideToolbar', {}, this.base.getFocusedElement());
    }
  },
  // ...
});
```

# Buttons

Buttons are a specific type of extension which will render a button into the toolbar, allowing for custom logic to run whenever the button is clicked.  The extension framework also allows the button extension to respond to the user's selection each time the selection changes to do things such as 'activate/deactivate' the button.  This allows for things like having the Bold button be 'activated' whenever the user's selection includes already bold text, or 'inactive' if the selection is not already bold.

## Example: HighlighterButton

You can find a demo of this example in the source code via [button-example.html](https://github.com/yabwe/medium-editor/blob/master/demo/button-example.html).

To interact with the demo, load the page from your fork in a browser via: 

`file://[Medium Editor Source Root]/demo/button-example.html`

## Define the Extension

As a simple example, let's create a button extension that will highlight the selected text by wrapping the selection in a `<mark>` element.  Whenever the user selects text which is already within a `<mark>` tag, the button should appear as 'active'.  If the text is already wrapped within a `<mark>` element, clicking the 'active' button will 'un-highlight' the text by removing the wrapping `<mark>` tag.

To start, we need to define the new extension and create a button which can appear in the toolbar:

```js
var HighlighterButton = MediumEditor.Extension.extend({
  name: 'highlighter'
});
```

We now have an extension named `'highlighter'` which we can pass into MediumEditor like this.

```js
var editor = new MediumEditor('.editable', {
  toolbar: {
    buttons: ['bold', 'italic', 'underline', 'highlighter']
  },
  extensions: {
    'highlighter': new HighlighterButton()
  }
});
```

**NOTE:** 

In order for the toolbar to look for a button to add to the toolbar, the name of the extension must be passed in the `toolbar.buttons` array.

## Create and Display a Button

Now that we have a base extension, we need to create an actual button element which can appear in the toolbar.

**CODE:**
```js
var HighlighterButton = MediumEditor.Extension.extend({
  name: 'highlighter',

  init: function () {
    this.button = this.document.createElement('button');
    this.button.classList.add('medium-editor-action');
    this.button.innerHTML = '<b>H</b>';
  },

  getButton: function () {
    return this.button;
  }
});
```

**PREVIEW:**
<p align="center"><img src="http://yabwe.github.io/medium-editor/img/button-example-01.png" /></p>

Here, we're implementing the the `init()` method to create our button, and then implementing the `getButton()` method as an accessor for our created button element.

After all the extensions are created, the toolbar will loop through the list of the `buttons` passed in via the `toolbar.buttons` option.  For each button name in that list, it will retrieve the extension with that name and see if it has implemented a `getButton()` method.  If it has, it will take the element returned by this and append it to the toolbar.

As a result, whenever we run our code and highlight some text, we now have 4 buttons: Bold, Italic, Underline, and our custom Highlighter button.

## Improve Appearance

Since all of MediumEditor's built-in buttons have font-awesome icons, let's enable font-awesome icons and update our button to use a font-awesome icon as well as have a tooltip on hover.

**CODE:**
```js
var HighlighterButton = MediumEditor.Extension.extend({
  name: 'highlighter',

  init: function () {
    this.button = this.document.createElement('button');
    this.button.classList.add('medium-editor-action');
    this.button.innerHTML = '<i class="fa fa-paint-brush"></i>';
    this.button.title = 'Highlight';
  },

  getButton: function () {
    return this.button;
  }
});

// Code for initializing MediumEditor
var editor = new MediumEditor('.editable', {
  toolbar: {
    buttons: ['bold', 'italic', 'underline', 'highlighter']
  },
  buttonLabels: 'fontawesome', // use font-awesome icons for other buttons
  extensions: {
    'highlighter': new HighlighterButton()
  }
});
```

**PREVIEW:**
<p align="center"><img src="http://yabwe.github.io/medium-editor/img/button-example-02.png" /></p>

To change the apperances, we have:

1. Changed the `innerHTML` of our button to be `<i class="fa fa-paint-brush"></i>` in the `init()` method
1. Added 'Highlight' as a title attribute to enable the tooltip
1. Passed the `buttonLabels: 'fontawesome'` option when initializing MediumEditor to enable font-awesome icons for all buttons in the toolbar

## Handle Button Click

Now let's make the button actually do something.  To do this, we'll be using a great open source library called [rangy](https://github.com/timdown/rangy) created by [Tim Down](https://github.com/timdown).  We'll be using the [CSS Class Applier Module](https://github.com/timdown/rangy/wiki/Class-Applier-Module) which allows us to wrap the selection in a specific element type.

**CODE:**
```js
rangy.init();

var HighlighterButton = MediumEditor.Extension.extend({
  name: 'highlighter',

  init: function () {
    this.classApplier = rangy.createCssClassApplier('highlight', {
        elementTagName: 'mark',
        normalize: true
    });
    
    this.button = this.document.createElement('button');
    this.button.classList.add('medium-editor-action');
    this.button.innerHTML = '<i class="fa fa-paint-brush"></i>';
    this.button.title = 'Highlight';

    this.on(this.button, 'click', this.handleClick.bind(this));
  },

  getButton: function () {
    return this.button;
  },

  handleClick: function (event) {
    this.classApplier.toggleSelection();
  }
});
```

**BEFORE:**
<p align="center"><img src="http://yabwe.github.io/medium-editor/img/button-example-02.png" /></p>

**AFTER:**
<p align="center"><img src="http://yabwe.github.io/medium-editor/img/button-example-03.png" /></p>

In order to initialize **rangy**, we've added a call to `rangy.init()` before the definition of our button extension, and we've also created an instance of the **CSS Class Applier** in the `init()` method.  We're creating a **CSS Class Applier** which will create a `<mark>` element with a `'highlight'` class on it.

In addition to initializing **rangy**, we've attached an event listener for the 'click' event of the button via the `this.on()` helper which we get by extending `MediumEditor.Extension`.  Our 'click' handler will then call the `toggleSelection()` method of the **CSS Class Applier**, which will then wrap the selection in a `<mark>` element.

After highlighting the text and clicking the button, the text now appears highlighted (see above).  You can see the resulting HTML below:

**HTML:**
<p align="center"><img src="http://yabwe.github.io/medium-editor/img/button-example-04.png" /></p>

**NOTE:** 

A great convienience of using the `toggleSelection()` method of the **CSS Class Applier** is that it will also unwrap the selection.  So, since we're always calling `toggleSelection()` when the button is clicked, if you highlight the same text and click the button again, the text will go back to normal and the `<mark>` element will be removed.

## Respond to Selection

The last piece of functionality we want is to have the button's appearance respond to what the user has selected.  We want the button to appear as 'active' if the selection occurs inside of a `<mark>` element, and we want to the button to appear as `inactive` if the selection is outside of a `<mark>` element.

**CODE:**
```js
rangy.init();

var HighlighterButton = MediumEditor.Extension.extend({
  name: 'highlighter',

  init: function () {
    this.classApplier = rangy.createCssClassApplier('highlight', {
        elementTagName: 'mark',
        normalize: true
    });
    
    this.button = this.document.createElement('button');
    this.button.classList.add('medium-editor-action');
    this.button.innerHTML = '<i class="fa fa-paint-brush"></i>';
    this.button.title = 'Highlight';

    this.on(this.button, 'click', this.handleClick.bind(this));
  },

  getButton: function () {
    return this.button;
  },

  handleClick: function (event) {
    this.classApplier.toggleSelection();
  },

  isAlreadyApplied: function (node) {
    return node.nodeName.toLowerCase() === 'mark';
  },

  isActive: function () {
    return this.button.classList.contains('medium-editor-button-active');
  },

  setInactive: function () {
    this.button.classList.remove('medium-editor-button-active');
  },

  setActive: function () {
    this.button.classList.add('medium-editor-button-active');
  }
});
```

**SELECTION IS HIGHLIGHTED:**
<p align="center"><img src="http://yabwe.github.io/medium-editor/img/button-example-05.png" /></p>

**SELECTION IS NOT HIGHLIGHTED:**
<p align="center"><img src="http://yabwe.github.io/medium-editor/img/button-example-06.png" /></p>

As shown above, now our button responds to what the user has selected.  To make this final piece work, we've implemented 4 extension methods:

1. **isAlreadyApplied(node)**
  * This will be called on each element which contains the user's selection, starting with the lowest element and climbing its ancestors.  If any of these elements are a `<mark>` element, we return `true` since that means the selection is higlighted.
1. **isActive()**
  * This should return whether the button is already active.  We check this by seeing if the `'medium-editor-button-active'` class already exists on the toolbar button. 
1. **setActive()**
  * This is called when we should make our button active (add the '`medium-editor-button-active'` class)
1. **setInactive()**
  * This is called when we should make our button inactive (remove the `'medium-editor-button-active'` class)

## Leverage Existing Button Code

Since a lot of the built-in buttons for MediumEditor do very similar things, we can leverage a large portion of the existing button code to help reduce the amount of code we need for our extension.  To take advantage of this, we can extend from the `MediumEditor.extensions.button` extension and re-use much of the functionality.  You can find this code in [`button.js`](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/button.js).

The result is a HighlighterButton extension which requires significantly less custom code:

```js
rangy.init();

var HighlighterButton = MediumEditor.extensions.button.extend({
  name: 'highlighter',

  tagNames: ['mark'], // nodeName which indicates the button should be 'active' when isAlreadyApplied() is called
  contentDefault: '<b>H</b>', // default innerHTML of the button
  contentFA: '<i class="fa fa-paint-brush"></i>', // innerHTML of button when 'fontawesome' is being used
  aria: 'Hightlight', // used as both aria-label and title attributes
  action: 'highlight', // used as the data-action attribute of the button

  init: function () {
    MediumEditor.extensions.button.prototype.init.call(this);

    this.classApplier = rangy.createCssClassApplier('highlight', {
      elementTagName: 'mark',
      normalize: true
    });
  },

  handleClick: function (event) {
    this.classApplier.toggleSelection();
  }
});
```

The built-in functionality we were able to take advantage of includes:

1. **getButton()**
  * The default button implementation will ensure the button is created using configurable custom options
1. **Button element properties**
  * `contentDefault`: default innerHTML of the button
  * `contentFA`: innerHTML of the button when 'fontawesome' is being used
  * `aria`: used as both the aria-label and title attributes of the button
  * `action`: the value of the `data-action` attribute of the button
1. **handleClick**
  * The default button implementation will attach the `handleClick` method as an event listener to the 'click' event of the button.  We've overriden `handleClick()` to do our own custom logic using the **CSS Class Applier**.
1. **isAlreadyApplied()** and **tagNames**
  * The default implementation of `isAlreadyApplied()` will use the `tagNames` array of element names to decide whether the button is implemented or not.  If a node with one of these `tagNames` is found, the button will be activated.
1. **isActive()**, **setActive()**, and **setInactive()**
  * The default button extension implements each of these methods, using whatever css class is configured as the `activeButtonClass` in MediumEditor (`'medium-editor-buttn-active'` by default)

***
## Button Interface

The only method that defines an extension as a **Button Extension** is the `getButton()` method. As long as the name of the **Button Extension** is passed via the `toolbar.buttons` option, and the `getButton()` method is implemented, then the toolbar will treat the extension as a **Button Extension**

### `getButton()`

If the name of an extension appears in the `toolbar.buttons` option, the MediumEditor toolbar will attempt to call this `getButton()` method on the extension. The `HTMLElement` returned by this method will be appended to the toolbar.

The `getButton()` method on each button will be called and appended to the toolbar in the order that they were specified in the `toolbar.buttons` option.

***
## Button Extension API

The following are properties and methods of the built-in button extension implementation (`MediumEditor.extensions.button`) that can be reused and/or overriden to make custom button extensions easier to create.

### `action` _(string)_

By default, the action argument to pass to MediumEditor.execAction() when the button is clicked.

The value of this will also be set as the value of the `data-action` attribute which will be set on the button.

**Example:**

The following would create a custom button extension which would 'bold' text via the built-in 'bold' support in the browser:

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  action: 'bold'
  
  // ... other properties/methods ...
})
```

***
### `aria` _(string)_

The value to add as both the `aria-label` and `title` attributes of the button.

**Example:**

The following would create a custom button extension which would have `'bold text'` as both the `aria-label` and the `title` attribute of the button in the toolbar:

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  aria: 'bold text'
  
  // ... other properties/methods ...
})
```

***
### `tagNames` _(Array)_
        
Array of element tag names that would indicate that this button has already been applied. If this action has already been applied, the button will be displayed as 'active' in the toolbar.

**NOTE:** 

`tagNames` is not used if `useQueryState` is set to `true`.

**Example:**

The following would create a custom button extension which would be 'active' in the toolbar if the selection is within a `<b>` or a `<strong>` tag:
      
```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  useQueryState: false,

  tagNames: ['b', 'strong'],
  
  // ... other properties/methods ...
})
```

***
### `style` _(Object)_

A pair of css property & value(s) that indicate that this button has already been applied. If this action has already been applied, the button will be displayed as 'active' in the toolbar.

**Properties of this object:**

* **prop** *[String]*: name of the css property
* **value** *[String]*: value(s) of the css property (multiple values can be separated by a '|')

**NOTE:** 

`style` is not used if `useQueryState` is set to `true`.

**Example:**

The following would create a custom button extension which would be 'active' in the toolbar if the `font-weight` was either `700` of `'bold'`:

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  useQueryState: false,

  style: {
    prop: 'font-weight',
    value: '700|bold'
  },
  
  // ... other properties/methods ...
})
```

***
### `useQueryState` _(boolean)_

Enables/disables whether this button should use the built-in `document.queryCommandState()` method to determine whether the action has already been applied.  If the action has already been applied, the button will be displayed as 'active' in the toolbar.

**Example:**

The following would create a custom button extension which would be enabled if the browser decided the text was 'bold':

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  action: 'bold',
  useQueryState: true,

  // ... other properties/methods ...
})
```

For Example: For 'bold', if this is set to true, the code will call `document.queryCommandState('bold')` which will return `true` if the browser thinks the text is already bold, and `false` otherwise.

***
### `contentDefault` _(string)_

Default innerHTML to put inside the button

***
### `contentFA` _(string)_

The innerHTML to use for the content of the button if the `buttonLabels` option for MediumEditor is set to `'fontawesome'`

**Example:**

The following is pulled from the HighlightButton example, which defines a button for both the default case, and when `fontawesome` icons are being used.

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  contentDefault: '<b>H</b>',
  contentFA: '<i class="fa fa-paint-brush"></i>',

  // ... other properties/methods ...
})
```

***
### `classList` _(Array)_

An array of classNames (strings) to be added to the button.

**Example:**

The following would create a custom button extension where the button element in the toolbar would have both a `custom-button` and a `custom-extension` class:

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  classList: ['custom-button', 'custom-extension'],

  // ... other properties/methods ...
})
```

***
### `attrs` _(Object)_

A set of key-value pairs to add to the button as custom attributes.

**Example:**

The following would create a custom button extension where the button element in the toolbar would have a `data-is-custom` attribute set to `true`:

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  attrs: {
    'data-is-custom': 'true'
  },

  // ... other properties/methods ...
})
```

***
### `handleClick(event)` _(function)_

The event listener called when the button is clicked.  The default built-in button will call `this.execAction(action)` when the button is clicked.

**Example:**

The following would create a custom button extension where the button would prompt the user for an action to execute:

```js
var CustomButtonExtension = MediumEditor.extensions.button.extend({
  name: 'custom-button-extension',

  handleClick: function (event) {
    var action = prompt("Please enter an action", "bold");
    if (action) {
      this.execAction(action);
    }
  },

  // ... other properties/methods ...
})
```

# Form Buttons

## Example: Anchor

## From Extension API
