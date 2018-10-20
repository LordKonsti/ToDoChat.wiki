## Konstibase API

**Constructor**
```js
import { KonstiFirebase} from './Firebase';
const kb = new KonstiBase();
```
### Authentifikation
**Sign in**
```js
//...
kb.authenticateWithFacebook().then(() => {
	//Success
}).catch(error => {
	console.error(error);
});

```
**Sign out**
```js
kb.signOut().then(() => {
	//Success
}).catch(error => {
	console.error(error);
});
```
**Get User**
```js
kb.getUser().then(user => {
	console.log(user);
});
```
Console Output :
```js
{
	uid : "...", // string 
	displayName: "...",  // string 
	email: "...", // string
	photoUrl: "...", // string
	uid: "..." // string
}
```
### Konsti Base Tasks 

**Get Tastks**
```js
kb.getTasks().then(data => {
	console.log(data);
}).catch(error => {
	console.error(error);
});
```
Console Output :
```js
[
	{
		id: "...", // string
		name: "...", // string
		created_at: 100, // number
		done_till: 100, // number
		status: true // boolen
	},
	{
		id: "...", // string
		name: "...", // string
		created_at: 100, // number
		done_till: 100, // number
		status: true // boolen
	}
]
```
**Create Tastks**
```js
let createData = {
	name: "...", // string
	done_till: 123456 // number
}
kb.createTask(createData).then(data => {
	console.log(data);
}).catch(error => {
	console.error(error);
});
```
Console Output :
```js
{
	id: "...", // string
	name: "...", // string
	created_at: 100, // number
	done_till: 123456, // number
	status: false // boolen
}
```
**Update Tastks**
```js
let task = {
	id: "...", // string
	name: "...", // string
	created_at: 100, // number
	done_till: 123456, // number
	status: true // boolen
}
kb.updateTask(task).then(data => {
	console.log(data);
}).catch(error => {
	console.error(error);
});
```
Console Output :
```js
{
	id: "...", // string
	name: "...", // string
	created_at: 100, // number
	done_till: 123456, // number
	status: false // boolen
}
```