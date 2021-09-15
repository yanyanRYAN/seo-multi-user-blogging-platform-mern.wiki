Before running anything, create a next.config.js environment variable file at the root of the frontend folder.

As of 2021/09/15 These are the variables to keep track of:
***
```javascript
//const withCSS = require('@zeit/next-css');  //depreicated https://www.npmjs.com/package/@zeit/next-css

module.exports = {
    publicRuntimeConfig: {
        APP_NAME: 'NAKAMAGARAGE',
        API_DEVELOPMENT: 'http://localhost:8000/api',
        PRODUCTION: false,
        DOMAIN_DEVELOPMENT: 'http://localhost:3000',
        DOMAIN_PRODUCTION: 'https://nakamagarage.com',
        FB_APP_ID: '',
        DISQUS_SHORTNAME: '',
        GOOGLE_CLIENT_ID:''
    }
};
```