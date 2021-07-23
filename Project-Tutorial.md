# Editing This is a Tutorial Project creating a Todos App using React with Bootstrap

**Steps to rebuild (reproduce) this tutorial**
Reference [https://create-react-app.dev/docs/](https://create-react-app.dev/docs/)

1. Create React App with
`yarn create react-app [name]`

Delete unused/ unwanted files:
app.css, logos, comments in index.html and other unnecessary files

2. Import Bootsrap and Sass-Node
`yarn add bootstrap`
`yarn add node-sass`
_it might having problems with versions use @4.14.1_

3. create your custom scss file in src/...
add the folowing to this file:
`// Override default variables before the import like
$body-bg: #000;

// Import Bootstrap and its default variables
@import '~bootstrap/scss/bootstrap.scss';`
and then adding this to your index.js file:
`import './custom.scss';`
See the [Reference Docs](https://create-react-app.dev/docs/adding-bootstrap/)for more information!