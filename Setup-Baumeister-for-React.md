Here are the steps you need to fulfil to get a nicely configured React up and running.

## 1. Add (and remove) dependencies

```bash
npm i -S react react-dom
npm i -D eslint-plugin-react babel-plugin-transform-react-jsx
npm rm -S jquery popper.js
```

We still need the CSS provided by Bootstrap. It’s up to you how to handle the JavaScript part. You might pull in on of the React Bootstrap adaptions. Like [React-Bootstrap](https://react-bootstrap.github.io/) or [reactstrap](https://reactstrap.github.io/).

2. ## Updating .babelrc

Add `transform-react-jsx` to the plugins:

```diff
 	"plugins": [
 		"syntax-dynamic-import",
+		"transform-react-jsx",
 		"transform-object-rest-spread",
```

3. ## Updating .eslintrc

```diff
 {
-  "extends": "baumeister",
+  "extends": [
+    "baumeister",
+    "plugin:react/recommended"
+  ],
+  "plugins": [
+    "react"
+  ],
   "parser": "babel-eslint",
   "parserOptions": {
-    "allowImportExportEverywhere": true
+    "allowImportExportEverywhere": true,
+    "ecmaFeatures": {
+      "jsx": true
+    }
```

4. ## Updating baumeister.json

Remove jQuery from the `ProvidePlugin` settings:

```diff
-    "ProvidePlugin": {
-      "$": "jquery",
-      "jQuery": "jquery"
-    }
+    "ProvidePlugin": {}
```

Set `useHandlebars` to `false`

## Updating markup

1. Remove handlebars files from `/src`
2. Create an empty `/src/index.html` file
3. Copy the content of `src/handlebars/layouts/default.hbs` to `/src/index.html`
4. Replace `{{{contents}}}` with `<div class="container"><div id="root" /></div>`
5. Delete `src/handlebars/`

```html
<div id="root" />
```

## Updating index.js

Replace importing Bootstrap with:

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
```

Replace the jQuery DOM ready function with:

```javascript
(async () => {
	// Wait with further execution until needed polyfills are loaded.
	await applyPolyfills();

	consoleErrorFix();
	ieViewportFix();

	function HelloWorld() {
		return <p>Hello World!</p>;
	}

	ReactDOM.render(
		<HelloWorld/>,
		document.getElementById('root')
	);

})().catch(err => {
	console.error(err);
});
```