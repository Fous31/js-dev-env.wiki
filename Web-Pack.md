Webpack:

Combiner l'ensemble des fichiers js et librairies dans un seul fichier

fichier de Configuration: 
webpack.config.js

`const path = require('path')

module.exports = {
  entry: './assets/js/app.js',
  watch : true,
  output: {
      path: path.resolve('./dist'),
      filename : 'bundle.js'
  }
}`

notion de module pour appliquer de transformation sur de fichier (babel par exemple)

uglify : plugin pour minifier le code
source-map : pour retrouver le fichier source lors du debuagge



