# MediumEditor Object API

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Initialization Functions](#initialization-functions)
  - [`MediumEditor(elements, options)`](#mediumeditorelements-options)
  - [`destroy()`](#destroy)
  - [`setup()`](#setup)
- [Event Functions](#event-functions)
  - [`on(target, event, listener, useCapture)`](#ontarget-event-listener-usecapture)
  - [`off(target, event, listener, useCapture)`](#offtarget-event-listener-usecapture)
  - [`subscribe(event, listener)`](#subscribeevent-listener)
  - [`unsubscribe(event, listener)`](#unsubscribeevent-listener)
  - [`trigger(name, data, editable)`](#triggername-data-editable)
- [Selection Functions](#selection-functions)
  - [`checkSelection()`](#checkselection)
  - [`exportSelection()`](#exportselection)
  - [`importSelection(selectionState)`](#importselectionselectionstate)
  - [`getFocusedElement()`](#getfocusedelement)
  - [`getSelectionParentElement(range)`](#getselectionparentelementrange)
  - [`restoreSelection()`](#restoreselection)
  - [`saveSelection()`](#saveselection)
  - [`selectAllContents()`](#selectallcontents)
  - [`selectElement(element)`](#selectelementelement)
  - [`stopSelectionUpdates()`](#stopselectionupdates)
  - [`startSelectionUpdates()`](#startselectionupdates)
- [Editor Action Functions](#editor-action-functions)
  - [`createLink(opts)`](#createlinkopts)
  - [`cleanPaste(text)`](#cleanpastetext)
  - [`execAction(action, opts)`](#execactionaction-opts)
  - [`pasteHTML(html, options)`](#pastehtmlhtml-options)
  - [`queryCommandState(action)`](#querycommandstateaction)
- [Helper Functions](#helper-functions)
  - [`delay(fn)`](#delayfn)
  - [`getExtensionByName(name)`](#getextensionbynamename)
  - [`serialize()`](#serialize)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Initialization Functions

### `MediumEditor(elements, options)`

Creating an instance of MediumEditor will:
* Convert all passed in elements into `contenteditable` elements.
* For any `<textarea>` elements, hide the `<textarea>`, create a new `<div contenteditable=true>` element, and ensure the 2 elements remain sync'd.
* Initialize any custom extensions or buttons passed in.
* Create any additional elements needed.
* Setup all event handling needed to monitor the editable elements.

**Arguments**

_**elements** (`String` | `HTMLElement` | `Array`)_:

1. `String`: If passed as a string, this is used as a selector in a call to `document.querySelectorAll()` to find elements on the page.  All results are stored in the internal list of **elements**.

2. `HTMLElement`: If passed as a single element, this will be the only element in the internal list of **elements**.

3. `Array`: If passed as an `Array` of `HTMLElement`s, this will be used as the internal list of **elements**.

_**options** (`Object`)_: 

Set of [custom options](https://github.com/yabwe/medium-editor/wiki/Options) used to initialize `MediumEditor`.

***
### `destroy()`
_tears down the editor if already setup, removing all DOM elements and event handlers_

***
### `setup()`
_rebuilds the editor if it has already been destroyed, recreating DOM elements and attaching event handlers_

## Event Functions

### `on(target, event, listener, useCapture)`
_attach a listener to a DOM event which will be detached when MediumEditor is deactivated_

***
### `off(target, event, listener, useCapture)`
_detach a listener to a DOM event that was attached via on()_

***
### `MediumEditor.subscribe(name, listener)`

Attaches a listener for the specified custom event name.

**Arguments**

1. _**name** (`String`)_:

  * Name of the event to listen to.  See the list of built-in [Custom Events](#custom-events) below.

2. _**listener(data, editable)** (`function`)_: 

  * Listener method that will be called whenever the custom event is triggered.

**Arguments to listener**

  1. _**data** (`Event` | `object`)_
    * For most custom events, this will be the browser's native `Event` object for the event that triggered the custom event to fire.
    * For some custom events, this will be an object containing information describing the event (depending on which custom event it is)
  2. _**editable** (`HTMLElement`)_
    * A reference to the contenteditable container element that this custom event corresponds to.  This is especially useful for instances where one instance of MediumEditor contains multiple elements, or there are multiple instances of MediumEditor on the page.
    * For example, when `blur` fires, this argument will be the `<div contenteditable=true></div>` element that is about to receive focus.

***
### `MediumEditor.unsubscribe(event, listener)`

Detaches a custom event listener for the specified custom event name.

**Arguments**

1. _**name** (`String`)_:

  * Name of the event to detach the listener for.

2. _**listener** (`function`)_: 

  * A reference to the listener to detach.  This must be a match by-reference and not a copy.

**NOTE**

  * Calling [destroy()](#destroy) on the MediumEditor object will automatically remove all custom event listeners.

***
### `MediumEditor.trigger(name, data, editable)`

Manually triggers a custom event.

1. _**name** (`String`)_:

  * Name of the custom event to trigger.

2. _**data** (`Event` | `object`)_:

  * Native `Event` object or custom data object to pass to all the listeners to this custom event.

3. _**editable** (`HTMLElement`)_:

  * The `<div contenteditable=true></div>` element to pass to all of the listeners to this custom event.

## Selection Functions

### `checkSelection()`
_manually trigger an update of the toolbar and extensions based on the current selection_

***
### `exportSelection()`
_return a data representation of the selected text, which can be applied via importSelection()_

***
### `importSelection(selectionState)`
_restore the selection using a data representation of previously selected text (ie value returned by exportSelection())_

***
### `getFocusedElement()`
_returns an element if any contenteditable element monitored by MediumEditor currently has focused_

***
### `getSelectionParentElement(range)`
_get the parent contenteditable element that contains the current selection_

***
### `restoreSelection()`
_restore the selection to what was selected the last time saveSelection() was called_

***
### `saveSelection()`
_internally store the set of selected text_

***
### `selectAllContents()`
_expands the selection to contain all text within the focused contenteditable_

***
### `selectElement(element)`
_change selection to be a specific element and update the toolbar to reflect the selection_

***
### `stopSelectionUpdates()`
_stop the toolbar from updating to reflect the state of the selected text_

***
### `startSelectionUpdates()`
_put the toolbar back into its normal updating state_

## Editor Action Functions

### `cleanPaste(text)`
_convert text to plaintext and replace current selection with result_

***
### `createLink(opts)`
_creates a link via the native `document.execCommand('createLink')` command_

***
### `execAction(action, opts)`
_executes an built-in action via document.execCommand_

***
### `pasteHTML(html, options)`
_replace the current selection with html_

***
### `queryCommandState(action)`
_wrapper around the browser's built in `document.queryCommandState(action)` for checking whether a specific action has already been applied to the selection._

## Helper Functions

### `delay(fn)` 
_delay any function from being executed by the amount of time passed as the **delay** option_

***
### `getExtensionByName(name)`
_get a reference to an extension with the specified name_

***
### `serialize()`
_returns a JSON object with elements contents_
