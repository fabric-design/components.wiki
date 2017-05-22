This description should help developers who just want to integrate our component into one of the popular build tools.

## Webpack 

### React

If you want to use our components in a React project which is build with webpack the integration is straight forward. 

1.  `npm i -D git+ssh://git@github.com:wholesale-design-system/scss.git#master`
1. `npm i -D git+ssh://git@github.com:wholesale-design-system/components.git#release`
1. For loading the styles directly from your node_modules you can use the following webpack configuration for loading sass files:
```javascript
    {
      test: /\.scss$/,
      include: /node_modules/,
      use: [{
        loader: 'style-loader',
      }, {
        loader: 'css-loader',
      }, {
        loader: 'sass-loader',
      }, {
        loader: 'string-replace-loader',
        query: {
          search: '([.]{2}\/){2}([node_modules]*)\/', // eslint-disable-line no-useless-escape
          replace: '~',
          flags: 'g',
        },
      }],
    },
```

We use the string-replace-loader to replace the relative import paths in our component scss to a sass-loader compatible import with the ~ . 
It basically changes all relative path imports of scss files from
```javascript
@import "../../node_modules/wholesale-styleguide-scss/variables";
@import "../../node_modules/wholesale-styleguide-scss/util";
```
to 
```javascript
@import "~wholesale-styleguide-scss/variables";
@import "~wholesale-styleguide-scss/util";
```

which can be then easily used with the sass-loader ([see](https://github.com/webpack-contrib/sass-loader#imports)).

Afterwards you can integrate a component easily with two components (eg WSHeader):
```javascript
import React from 'react';
import { WSHeader } from 'styleguide-web-components/dist/commonjs/index';
import 'styleguide-web-components/dist/commonjs/ws-header/ws-header.scss';

export default class HomePage extends React.PureComponent { // eslint-disable-line react/prefer-stateless-function
  render() {
    return (
      <div>
        <WSHeader title="Test title" />
        <h1>
          Here we go!
        </h1>
       </div>
    );
  }
}
```