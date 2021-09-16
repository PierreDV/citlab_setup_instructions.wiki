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
* In `app/javascript/packs/application.js`,
```
import 'controllers'
```
* In `app/javascript/controllers/index.js`,
```
import { Application } from "stimulus"
import { definitionsFromContext } from "stimulus/webpack-helpers"

const application = Application.start()
const context = require.context(".", true, /\.js$/)
application.load(definitionsFromContext(context))
```

### Rspec installation
* `echo 'gem "rspec-rails", group: [:development, :test]' >> Gemfile`
* `bundle install`
* `rails g rspec:install`
* `rails db:migrate && rails db:test:prepare`
