# Welcome to the wiki!

## Technical details

The project uses `node.js` on the backend, and a mixture of html and css for our frontend. In order to aid frontend development, we have used the `bootstrap` framework as a basis for our css. The core Bootstrap distribution is installed by `npm`.

The core library we use is `express`: a lightweight Javascript web server. Further documentation on that can be found [here](http://expressjs.com/).

### `app.js`
This is the core js page. Here, we expose resource paths, specify our view engine and specify the location of our routes.

### routes
This specifies preprocessing before delivering processed `ejs` files to the end users

### views
This stores templates, which represent composable html pages that can be served to the user

### Other directories
`css` and `img` are used for static resources.