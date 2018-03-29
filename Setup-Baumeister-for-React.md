_This guide is based on the latest Baumeister [v3.0.0-beta.1](https://github.com/micromata/Baumeister/releases)_

Here are the steps you need to fulfil to get a nicely configured React up and running.

## 1. Add (and remove) dependencies

```bash
npm i -S react react-dom
npm i -D eslint-plugin-react babel-plugin-transform-react-jsx babel-plugin-transform-class-properties
npm rm -S jquery popper.js
```

_**Note:** We still need the CSS provided by Bootstrap. It’s up to you how to handle the JavaScript part. You might pull in on of the React Bootstrap adaptions like [React-Bootstrap](https://react-bootstrap.github.io/) or [reactstrap](https://reactstrap.github.io/)._

## 2. Updating /.babelrc

Add `transform-react-jsx` to the plugins:

```diff
 	"plugins": [
 		"syntax-dynamic-import",
+		"transform-class-properties",
+		"transform-react-jsx",
 		"transform-object-rest-spread",
```

## 3. Updating /.eslintrc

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

## 4. Updating /baumeister.json

Set `useHandlebars` to `false`:

```diff
-  "useHandlebars": true,
+  "useHandlebars": false,
```

Remove jQuery from the `ProvidePlugin` settings:

```diff
-    "ProvidePlugin": {
-      "$": "jquery",
-      "jQuery": "jquery"
-    }
+    "ProvidePlugin": {}
```

## 5. Updating /build/webpack/config.dev-server.js

```diff
	port: isDevMode() ? 3000 : 3001,
-	overlay: true
+	overlay: true,
+	historyApiFallback: true
```

## 6. Updating markup

1. Remove handlebars files from `/src`
1. Create an empty `/src/index.html` file
1. Copy the content of `src/handlebars/layouts/default.hbs` to `/src/index.html`
1. Replace `{{{contents}}}` with `<div class="container"><div id="root" /></div>`
1. Add `<base href="/">` to the `<head>`
1. Delete `src/handlebars/`

## 7. Updating index.js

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