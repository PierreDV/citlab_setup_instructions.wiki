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
* in `app/javascript/packs/application.js` add,
```
import 'bootstrap'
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
