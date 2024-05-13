HTTP requests are used to transform and fetch the data from servers like(db).

Http requests are nothing but calling various methods, including the browser's built-in fetch API, libraries like Axios, or Vue's own vue-resource library.

ex: we have firebase db and we need some data to perform some operations on UI.

using http requests methods we will fetch data we can use axios , fetch built in method also

`fetch('http://localhost:5000/api/userData).then((res)=>{ return res});`


the res property will return the userData.

we have different methods
like get to fetch the data.

post to inser the new user data to db.

patch to update specific user data.

delete , to delete one person data or all data from a table.