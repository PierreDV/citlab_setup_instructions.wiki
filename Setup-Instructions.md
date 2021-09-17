# Assignment setup instructions

### Steps:

#### Postgreesql

* Ensure docker is not active
* `brew services start postgresql` 

#### App setup

* `cd Workspace/citizenlab`
* `rails new citizenlab_assignment -T --databasse=postgresql`
* `cd citizenlab_assignment`
* `bundle`
* `rails db:create`
* `rails db:migrate`
* `rails s`

#### Stimulus installation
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

#### Bootstrap installation
* `yarn add bootstrap@5.0.0-beta2`
* `yarn add @popperjs/core@2.0.0-alpha.1`
* `mkdir app/frontend`
* `touch app/javascript/bootstrap_js_files.js`
* in `app/javascript/bootstrap_imports.js` add
```
// import 'bootstrap/js/src/alert'  
// import 'bootstrap/js/src/button'  
// import 'bootstrap/js/src/carousel'  
// import 'bootstrap/js/src/collapse'  
// import 'bootstrap/js/src/dropdown'  
// import 'bootstrap/js/src/modal'  
// import 'bootstrap/js/src/popover'  
// import 'bootstrap/js/src/scrollspy'  
// import 'bootstrap/js/src/tab'  
// import 'bootstrap/js/src/toast'  
// import 'bootstrap/js/src/tooltip' 
```
* uncomment whatever you need.
* in `app/javascript/packs/application.js` add,
```
import '../bootstrap_imports.js'
```
* `touch app/javascripts/packs/application.scss`
* in `app/javascript/packs/application.scss` add,
```
@import "~bootstrap/scss/bootstrap"; 
```
* in `app/views/layouts/application.html.erb` change,
```
<%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
```
to
```
<%= stylesheet_pack_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
```
* `bin/rails assets:clobber`
* `bin/rails webpacker:compile`

#### Rspec installation
* `echo 'gem "rspec-rails", group: [:development, :test]' >> Gemfile`
* `bundle install`
* `rails g rspec:install`
* `rails db:migrate && rails db:test:prepare`
