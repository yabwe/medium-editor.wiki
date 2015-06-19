# Extensions (v5.0.0)

## What is an Extension?
**Extensions** are custom actions or commands that can be passed in via the `extensions` option to medium-editor.  They can replace existing buttons if they share the same name, or can add additional custom functionality into the editor.  Extensions can be implemented in any way, and just provide a way to hook into medium-editor.  New extensions can be created by extending the exposed `MediumEditor.Extension` object via `MediumEditor.Extension.extend()`.

##### Examples of functionality that are implemented via built-in extensions:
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

##### Examples of custom built external extensions:
* [MediumEditor markdown](https://github.com/IonicaBizau/medium-editor-markdown)
  * A Medium Editor extension to add markdown support.
* [MediumEditor Insert Plugin](https://github.com/orthes/medium-editor-insert-plugin)
  * Enables users to insert into the editor various types of content like images or embeds.


## What is a Button?
**Buttons** are a specific type of Extension which have a contract with the MediumEditor toolbar.  Buttons have specific lifecycle methods that MediumEditor and the toolbar use to interact with these specific types of Extensions.  These contract create easy hooks, allowing custom buttons to:
* Display an element in the toolbar _(ie a clickable button/link)_
* Execute an action on the editor text when clicked _(ie bold, underline, blockquote, etc.)_
* Update the appearance of the element based on the user selection _(ie the bold button looks 'active' if the selected text is already bold, 'inactive' if the text is not bold)_

##### All of the built-in MediumEditor buttons are just Button Extensions with different [configuration](https://github.com/yabwe/medium-editor/blob/master/src/js/defaults/buttons.js):
* bold, italic, underline, strikethrough
* subscript, superscript
* image
* quote, pre
* orderedlist, unorderedlist
* indent, outdent
* justifyLeft, justifyCenter, justifyRight, justifyFull
* h1, h2, h3, h4, h5, h6
* removeFormat

##### Examples of custom built external buttons:
* [MediumEditor tables](https://github.com/yabwe/medium-editor-tables)
  * Extension to add a table button/behavior to MediumEditor
* [MediumEditor Custom HTML](https://github.com/jillix/medium-editor-custom-html)
  * An extension that inserts custom HTML using a new button in the Medium Editor toolbar
* [MediumButton](https://github.com/arcs-/MediumButton)
  * Extends your Medium Editor with the possibility add buttons.


## What is a Form Extension?
**Form Extensions** are a specific type of Button Extension which collect input from the user via the toolbar.  Form Extensions extend from Button, and thus inherit all of the lifecycle methods of a Button.  In addition, Form Extensions have some additional methods exposed to interact with MediumEditor and provide some common functionality.

##### Built-in Form Extensions
* [Anchor Button](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/anchor.js)
  * The `'anchor'` Button is actually a form extension, which when clicked, prompts the the user for a url (as well as some optional checkboxes) via a control in the toolbar and converts the selected text into a link.  If the selection is already a link, clicking the button unwraps text within the anchor tag.
* [FontSize Button (beta)](https://github.com/yabwe/medium-editor/blob/master/src/js/extensions/fontsize.js)
  * The `'fontsize'` Button is a form extension, which when clicked, allows the user to modify the size of the existing text via a control in the toolbar.


# Extensions

## Example: DisableContextMenuExtension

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
new MediumEditor('.editable', {
  extensions: {
    'disable-context-menu': new DisableContextMenuExtension()
  }
});
```

### Attaching To Click

To make the extension actually do something, we'll want to attach to the `click` event on any **elements** of the editor.  We can set this up by implementing the `init()` method, which is called on every Extension during setup of MediumEditor:

```js
var DisableContextMenuExtension = MediumEditor.Extension.extend({
  name: 'disable-context-menu',

  init: function () {
    this.base.subscribe('editableClick', this.handleClick.bind(this));
  },

  handleClick: function (event, editable) { }
});
```

Here, we're leveraging some of the helpers that are available to all Extensions.

* We're using `this.base`, which is a reference to the MediumEditor instance.
* We're using `this.base.subscribe()`, which is a method of MediumEditor for subscribing to custom events.
* We're using the [`editableClick` custom event](https://github.com/yabwe/medium-editor/wiki/Custom-Events#editableclick), which will automatically attach to the native `click` event, but for all of the **elements** within the editor (since MediumEditor supports passing multiple elements).

**NOTE**

* There are a few helper methods that allow us to make calls directly into the MediumEditor instance without having to reference `this.base`. One of them is a reference to the `subscribe()` method, so instead of the above code we can just use `this.subscribe('editableClick', this.handleClick.bind(this))`

### Adding Functionality

So, the last piece we need is to handle the click event and, if it's a right-click, prevent the default action:

```js
var DisableContextMenuExtension = MediumEditor.Extension.extend({
  name: 'disable-context-menu',

  init: function () {
    this.subscribe('editableClick', this.handleClick.bind(this));
  },

  handleClick: function (event, editable) { 
    if ((event.which && event.which === 3) ||
        (event.button && event.button === 2)) {
      event.preventDefault();
    }
  }
});
```

### Leveraging [Custom Event](https://github.com/yabwe/medium-editor/wiki/Custom-Events) Listeners

Let's say we wanted to allow users to be able to set an attribute on any of the **elements** which would disable our extension (thus allowing right-click).  Since this could happen at any point, we can't just not attach the event handler, we'll need to inspect the editor element on each click.  One way to accomplish this would be to leverage one of the features of custom events, where the 2nd argument is always the editable that triggered the event.  So, let's use the 2nd argument of the custom event listener to detect if a `data-allow-right-click` attribute exists on the element.

```js
var DisableContextMenuExtension = MediumEditor.Extension.extend({
  name: 'disable-context-menu',

  init: function () {
    this.subscribe('editableClick', this.handleClick.bind(this));
  },

  handleClick: function (event, editable) {
    if (editable.getAttribute('data-allow-right-click')) {
      return;
    }

    if ((event.which && event.which === 3) ||
        (event.button && event.button === 2)) {
      event.preventDefault();
    }
  }
});
```

**NOTE**

For events like `click`, we could always use `currentTarget` and not need to use the reference to the editable element.  However, there may be times when we want to trigger one of these events manually, and this allows us to specify exactly which editable element we want to trigger the event for.  It's also a handy standardization for events which are more complicated, like the custom `focus` and `blur` events.

## Extensions API


# Buttons

## Example: Highlight Button

## Button Extension API


# Form Buttons

## Example: Anchor

## From Extension API

