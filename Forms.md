
Forms in Vue.js are used for collecting and validating user data. Using form inputs and v-modal in vue.js a two-way binding will be created which bind the data with input properties.

vue formulate is not supporting to vue3.

vuelidate: vuelidate is a form validation library. it provide simple way to provide logic for input validations.

using usevalidate() and providing rules to data properties which will add those rules to input fields;

`ex:<input v-modal="name"/>`

`export default{`

`data(){`
`return{`
`v$:useValidate(),`
`name:''`
`}}`
`validations(){`
`return{`
`name:{`
`required:`
`minLength:minLength(3)`
`}`
`}`
`}`


In above code vuelidate library will provide the usevalidate(),required and minLength built in validators 

we need to include the rules for each property and using usevalidate() property it will apply the validation for name on input field.