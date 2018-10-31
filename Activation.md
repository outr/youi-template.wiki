# Activation

While Activation is a part of YouI directly, it is highly leveraged in youi-template to provide screen activation functionality.

Activation is represented by one or more `<activation>` tags in the HTML that are processed as part of rendering the page.

Example:
```html
<html>
<body>
<activation>
#myButton.onClick(link("/next-page"))
</activation>
</body>
</html>
```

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

## Remove Class
Removes a class from the selector's class list.

**Example:**
```javascript
#myInput.removeClass("active")
```

## Replace Content
Replaces the `innerHTML` value for the selector.

**Example:**
```javascript
#myDiv.replaceContent("New content!")
```

## Replace Attribute
Replaces an attribute value on the selector by the supplied attribute name.

**Example:**
```javascript
#myInput.replaceAttribute("value", "New Value")
```

## Alert
Fires a JavaScript alert notification. Useful mostly for testing.

**Example:**
```javascript
alert("Hello, World!")
```

## Call
Calls an arbitrary block of JavaScript.

**Example:**
```javascript
call(document.body.innerHTML += 'Arbitrary content!')
```

## Test
Defines the wrapped instruction to only be applied when testing/development. This is useful for things like a login button that would normally submit the login form, but for the purposes of testing, you want it to take you to the logged in page.

**Example:**
```javascript
test(#loginSubmit.onClick(link("/dashboard")))
```

## Link
Links to another page via SPA functionality (History.push).

**Example:**
```javascript
#myLink.onClick(link("/next-page"))
```

## On Click
Adds an event listener to invoke the enclosed instruction when the selector is clicked.

**Example:**
```javascript
#myLink.onClick(alert("This should take you to the dashboard, but it doesn't yet."))
```

## On Checked
Adds an event listener to invoke the enclosed instruction when the selector is "checked". Of course, this is only applicable to an HTML input field.

**Example:**
```javascript
#myCheckbox.onChecked(#myContent.addClass("show"))
```

## On Unchecked
Adds an event listener to invoke the enclosed instruction when the selector is "unchecked". Of course, this is only applicable to an HTML input field.

**Example:**
```javascript
#myCheckbox.onUnchecked(#myContent.addClass("hide"))
```