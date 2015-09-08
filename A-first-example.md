```javascript
var NanoFlux = require('./src/nanoflux');
var component = require('./component');

// create dispatchers with some actions
// The action names will be mapped to a stores functions using a simple convention
var myDispatcher = NanoFlux.createDispatcher('myDispatcher',['action1', 'action2']);
var myDispatcher1 = NanoFlux.createDispatcher('myDispatcher1', ['action3']);

var myStore = NanoFlux.createStore( {

    // when connecting the actions passed to dispatcher they will be mapped to 
    // the functions of a store named  'on<ActionName>'
    onAction1 : function(test){
        console.log("Action 1: " + test);
        this.notify({data: test});
    },

    onAction2 : function(test){
        console.log("Action 2: " + test);
        this.notify({data: test});
    },

    onAction3 : function(test){
        console.log("Action 3: " + test);
        this.notify({data: test});
    }
});

// connect to multiple dispatchers is possible either
myStore.connectTo([myDispatcher, myDispatcher1]);

// use in components
component.test();
```

The component may look like this:

```javascript
var NanoFlux = require("./src/nanoflux");

function Component(){

    this.onNotify = function(data){
        // do something here, when a store changed notification
        console.log(JSON.stringify(data));
    };

    this.test = function(){
        // use the dispatcher 
        var dispatcher = NanoFlux.getDispatcher('myDispatcher');
        // tell the dispatcher where to describe
        // The idea is to entirely hide the store behind the dispatcher, so
        // instead of listening to the store, we listen to it indirectly using the dispatcher.
        // TODO: allow store selection for multiple connected stores
        var subscription = dispatcher.subscribe(this, this.onNotify);

        // This is part of the fluxy way
        // we do not use events for communication, but a functional approach
        // Have a look at the functions signature in the connected store
        dispatcher.action1("test 1");
        dispatcher.action2("test 2");

        // do not listen anymore to the dispatcher/store
        subscription.unsubscribe();

        // nothing will happen!
        dispatcher.action1("test 1.2");

    };
}

module.exports = new Component();


```


