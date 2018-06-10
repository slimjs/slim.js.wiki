[Chat on gitter](https://gitter.im/slim-js/Lobby?utm_source=share-link&utm_medium=link&utm_campaign=share-link)

# Fast and lightweight web-components microframework

### Is this another framework
No! It's a slim code layer that adds superpowers to custom elements, using browser's native API.
But... wait! there's more:
- It has built-in data binding
- It's extensible
- It feels like a framework (but in a good way)
- It's ~5K GZipped
- No tools required. Works out of the box

## Hello world example

```js
Slim.tag(
  'hello-world', // element tag name

  '<span>Hello, {{who}}</span>', // element template as string

  class HelloWorld extends Slim {
    constructor () {
      super();
      this.who = 'World';
    }

    // native API
    static get observedAttributes () {
      return ['who'];
    }

    // bind attributes to properties
    // when 'who' attribute changed - it is reflected to the property, and the component alters the relevant text node.
    get autoBoundAttributes() {
       return ['who'];
    }
  }
);
```

```html
<hello-world>Web-Components</hello-world>
```

## Standards compilant
- es6
- web-components V1
- no transpiling or compilation required

## Tools free
- add Slim.js to your project and your'e good to go

# Documentation
- [Developer's Guide](http://slimjs.com)

The documentation site is built with Slim.js. Check out the source code, it's easy.

### Contributors are welcome.

*USE THE PLATFORM*

[![Support slim.js](https://liberapay.com/assets/widgets/donate.svg)](https://liberapay.com/eavichay/donate)