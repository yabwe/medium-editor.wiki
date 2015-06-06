# MediumEditor Custom Events Overview

MediumEditor exposes a variety of custom events for convienience when using the editor with your web application.  You can attach and detach listeners to these custom events, as well as manually trigger any custom events including your own custom events.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [API Methods](#api-methods)
  - [`MediumEditor.subscribe(name, listener)`](#mediumeditorsubscribename-listener)
    - [`name` _(string)_](#name-_string_)
    - [`listener(data, editable)` _(function)_](#listenerdata-editable-_function_)
  - [`unsubscribe(event, listener)`](#unsubscribeevent-listener)
    - [`name` _(string)_](#name-_string_-1)
    - [`listener` _(function_)_](#listener-_function__)
  - [`trigger()`](#trigger)
- [Custom Events](#custom-events)
  - [`externalInteraction`](#externalinteraction)
  - [`blur`](#blur)
  - [`focus`](#focus)
  - [`editableInput`](#editableinput)
  - [`editableClick`](#editableclick)
  - [`editableBlur`](#editableblur)
  - [`editableKeypress`](#editablekeypress)
  - [`editableKeyup`](#editablekeyup)
  - [`editableKeydown`](#editablekeydown)
  - [`editableKeydownEnter`](#editablekeydownenter)
  - [`editableKeydownTab`](#editablekeydowntab)
  - [`editableKeydownDelete`](#editablekeydowndelete)
  - [`editableMouseover`](#editablemouseover)
  - [`editableDrag`](#editabledrag)
  - [`editableDrop`](#editabledrop)
  - [`editablePaste`](#editablepaste)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## API Methods

Use the following methods of [MediumEditor](https://github.com/yabwe/medium-editor/wiki/MediumEditor-Object-API) for custom event interaction:

### `MediumEditor.subscribe(name, listener)`

Attaches a listener for the specified custom event name.

#### `name` _(string)_

Name of the event to listen to.  See the list of built-in [Custom Events](#custom-events) below.

#### `listener(data, editable)` _(function)_

Listener method that will be called whenever the custom event is triggered.

**Arguments to listener**

* `data`
  * For most custom events, this will be the browser's native `Event` object for the event that triggered the custom event to fire.
  * For some custom events, this will be an object containing information describing the event (depending on which custom event it is)
* `editable`
  * A reference to the contenteditable container element that this custom event corresponds to.  This is especially useful for instances where one instance of MediumEditor contains multiple elements, or there are multiple instances of MediumEditor on the page.
  * For example, when `blur` fires, this argument will be the `<div contenteditable=true></div>` element that is about to receive focus.

### `unsubscribe(event, listener)`

Detaches a custom event listener for the specified custom event name.

#### `name` _(string)_

Name of the event to detach the listener for.

#### `listener` _(function_)_

A reference to the listener to detach.  This must be a match by-reference and not a copy.

**NOTE**

Calling [destroy()](#destroy) on the MediumEditor object will automatically remove all custom event listeners.

### `trigger()`

## Custom Events

### `externalInteraction`

### `blur`

### `focus`

### `editableInput`

### `editableClick`

### `editableBlur`

### `editableKeypress`

### `editableKeyup`

### `editableKeydown`

### `editableKeydownEnter`

### `editableKeydownTab`

### `editableKeydownDelete`

### `editableMouseover`

### `editableDrag`

### `editableDrop`

### `editablePaste`