# Activation

While Activation is a part of YouI directly, it is highly leveraged in youi-template to provide screen activation functionality.

## Selectors

Most of the instructions utilize selectors to determine what DOM elements to be applied to. A selector is any valid CSS selector (https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors).

## Conditionals
Provides a mechanism to evaluate a condition, and execute an instruction. You can include true and false (`condition ? ifTrue : ifFlase`) results, just true (`condition ? ifTrue`), or just false (`condition : ifFalse`)

**Available Conditionals:**
* hasClass: Invoked on a selector (`selector.hasClass("class-name")`)

**Example:**
```javascript
#myInput.hasClass("active") ? .blocks.addClass("myinput-active") : .blocks.removeClass("myinput-active")
```

## Set Title
Provides the ability to set the page title.

**Example:**
```javascript
title = "My Page"
```

## Add Class
Adds a class to the selector's class list.

**Example:**
```javascript
#myInput.addClass("active")
```

* Remove Class
* Replace Content
* Replace Attribute
* Alert
* Call
* Test
* Link
* On Click
* On Checked
* On Unchecked
* Comment