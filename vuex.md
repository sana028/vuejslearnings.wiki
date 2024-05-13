 Vuex is a  centralized store for all the components in an application, 
 with rules ensuring that the state can only be mutated for a specific logic.

![image](https://github.com/sana028/vuejslearnings/assets/81807673/5f6f1e44-bb34-451e-b5cc-9879a5adfcb9)

the purpose of the store is when we have multiple components which shares a common state:

 1.Multiple components may depend on the same logic and same state data.
 2.Actions from different components may need to mutate the same piece of state.

when we are building a large project handling huge amount data will be tedious. but using store we can define and separate the logic and state
where we are going to reuse these in other components.

using create store we will create a store inside store we will work on

state : to define the data .

getters: it is used like computed properties.

mutations: these are synchronous functions where we write logic to mutate the state data.

actions: actions are asynchronous functions where we mostly include the helper functions like api calls.

modules: in vuex we will have nested store modules also where we used to divide the huge logic into modules which will make easy to us to use these
        on a specific component for specific logic.

`import { createStore } from 'vuex'`


`const store = createStore({`
  `state () {`
    `return {`
      `count: 0`
    `}`
  `},`
  `mutations: {`
    `increment (state) {`
      `state.count++`
    `}`
  `}`
`})`

`// Install the store instance as a plugin`
`app.use(store)`