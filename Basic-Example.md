If you have the object FooRepo registered like the example below:

```javascript
// app/initializers/register-repos.js

import FooRepo from 'app/repos/foo';

export function initialize(container, application) {
    application.register('repos:foo', FooRepo);
}

export default {
    name: 'register-repos',
    initialize: initialize
};
```

You can then create a function (injectRepos) that will allow for the injection of the FooRepo.

```javascript
// app/controllers/foo

import Ember from 'ember'
import inject from 'ember-cli-injection/inject';

var injectRepos = inject('repos');

var FooController = Ember.Controller.extend({
    fooRepo: injectRepos('foo'),
    doSomething: function() {
        this.get('fooRepo').doStuff();
    }
});

export default FooController;
```