To get started the objects that will be injected need to be registered with the application, like the following:

```javascript
// app/initializers/inject

import FooRepo from 'app/repos/foo';
import BarRepo from 'app/repos/bar';
import TaskManager from 'app/managers/task';

export function initialize(container, application) {
    application.register('repos:foo', FooRepo);
    application.register('repos:bar', BarRepo);
    application.register('managers:task', TaskManager);
}

export default {
    name: 'inject',
    initialize: initialize
};
```

Once the objects have been registered, create a function that can be used for injecting the objects of that specific type. When calling the function inject with repos, the returned function will look for only repos type objects. See example below:

```javascript
// app/utils/inject

import inject from 'ember-cli-injection/inject';

var injectRepos = inject('repos');
var injectManagers = inject('managers');

export {injectRepos, injectManagers};
```

Finally, to inject the objects, import the function(s) declared above. The injected object can be name anything, but the if the name of the injected object differs from how the object was registered, the registered name will need to be provided in the injectRepos function.

```javascript
// app/controllers/foo

import Ember from 'ember'
import {injectRepos, injectManagers} from 'app/utils/inject';

var FooController = Ember.Controller.extend({
    // this is registered as "repos:foo" so if the property is "fooRepo"
    // injectRepos will need to take "foo" to find the correct object
    fooRepo: injectRepos('foo'),
    taskManager: injectManagers('task'),
    // because this is registered as "repos:bar" the property name of bar
    // will be passed to the injectRepos and the correct object will be found
    // this is because injectRepos is a computed property
    bar: injectRepos(),
    doAllTheThings: function() {
        this.get('fooRepo').doStuff();
        this.get('bar').doSomething();
        this.get('taskManager').finish();
    }
});

export default FooController;
```