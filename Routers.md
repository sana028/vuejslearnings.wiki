In vue js vue routers are used to navigate from one page to another page 

we will do the navigation in vuejs using vue -router and defining the routers  
using createrouter it will create routers for the component  and with createwebhistory it will handle the previous navigated history paths .
  
`const router = createRouter({`
    `history: createWebHistory(),`
    `routes: [`
        `{ path: '/home', component: home },`
        `{ path: '/food', component: FoodItems },`
    `]`
`});`

like above code we need to create router and add that router in main.js as globally applicapable .

after that we can start using routers using router -view and router -link 

`use The <router-link>Component`

`for Router link we will provide the path of component like `
`<router-link to="/home>home</router-link>`

when we click on  link this will navigate and handle the URL to render the specific componet


### Use The <router-view> Component
To change the content on our page with the new router,  it allows Vue Router to change the URL without reloading the page.
using router view  component tells Vue Router where to render the current route component. 
` <main>`
    `<RouterView />`
  `</main>`

