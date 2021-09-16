# Assignment setup instructions

## Steps:

### Postgreesql

* Ensure docker is not active
* `brew services start postgresql` 

### App setup

* `cd Workspace/citizenlab`
* `rails new citizenlab_assignment --databasse=postgresql`
* `cd citizenlab_assignment`
* `bundle`
* `rails db:migrate`
* `rails s`

### Stimulus installation
* `yarn add stimulus`
* `mkdir app/javascript/controllers`
* `touch app/javascript/controllers/index.js`
* In `app/javascript/packs/application.js` add,
```
import 'controllers'
```
* In `app/javascript/controllers/index.js` add,
```
import { Application } from "stimulus"
import { definitionsFromContext } from "stimulus/webpack-helpers"

const application = Application.start()
const context = require.context(".", true, /\.js$/)
application.load(definitionsFromContext(context))
```

### Bootstrap installation
* `yarn add bootstrap@5.0.0-beta2`
* `yarn add @popperjs/core@2.0.0-alpha.1`
* `mkdir app/frontend`
* `mkdir app/frontend/js && touch app/frontend/js/bootstrap_js_files.js`
* in `app/frontend/js/bootstrap_js_files.js` add
```
// import 'bootstrap/js/src/alert'  
// import 'bootstrap/js/src/button'  
// import 'bootstrap/js/src/carousel'  
import 'bootstrap/js/src/collapse'  
import 'bootstrap/js/src/dropdown'  
// import 'bootstrap/js/src/modal'  
// import 'bootstrap/js/src/popover'  
import 'bootstrap/js/src/scrollspy'  
// import 'bootstrap/js/src/tab'  
// import 'bootstrap/js/src/toast'  
// import 'bootstrap/js/src/tooltip' 
```
* 
### Rspec installation
* `echo 'gem "rspec-rails", group: [:development, :test]' >> Gemfile`
* `bundle install`
* `rails g rspec:install`
* `rails db:migrate && rails db:test:prepare`
