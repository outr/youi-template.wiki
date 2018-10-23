There are several custom tags that this templating library adds to the standards of HTML.

## Include Tag
The `<include>` tag offers the ability to include partial pages within a page. This can be supplied as either a block (`<include/>`) or enclosing other content (`<include>...</include>`).

### Attributes
* `src`: Defines the partial page file name to include

### Block Reference
When used as a block reference (`<include/>`), the partial page will be injected as-is.

**Example:**
```html
<include src="my-partial.html"/>
```

### Enclosing Reference
When used as an enclosing reference (`<include>...</include>`) it is expected the partial page referenced will contain a `<content/>` tag representing where the body of the include tag should be placed.

**Example:**

> Page
```html
<include src="main.html">
<h1>Page</h1>
<div>Content here</div>
</include>
```

> Partial (`main.html`)
```html
<html>
<head>
<title>Website</title>
</head>
<body>
<content/>
</body>
</html>
```

> Result
```html
<html>
<head>
<title>Website</title>
</head>
<body>
<h1>Page</h1>
<div>Content here</div>
</body>
</html>
```