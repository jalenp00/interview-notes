- REST: Representational State Transfer
- API: Application Programming Interface
- Uses http requests to perform CRUD operations using stateless communication
- REST Principles
	- Pros
		- Loosely Coupled
		- Scalable
		- Separation of concerns
	- Stateless
		- Each request has all the info needed by the server to fulfill the request
	- Client-Server
		- Separation of concerns with client-side and server-side logic
	- Stateless
		- There is no regard for the state between the client and server. Each request is self-sufficient and there is no continuous connection
		- HTTP REQUEST MUST CONTAIN ALL NECESSARY DATA 
			- Ex. Auth tokens and request parameters
	- Uniformity of the interface
	- Caching
		- Server checks for changes in the request data to avoid redundancy
	- Layered Architecture
		- Client does not care if the api endpoint calls other api or interacts with other servers for things like data storage, authentication or data processing
- Versioning
	- Which version of the api endpoint do you want
	- Types
		- Path Variables (Usually for Get)
			- ```GET /users/123
			- ![[Pasted image 20241028104507.png]]
		- query parameters (Usually for GET)
			-```GET /users?username=johndoe
			- ![[Pasted image 20241028104529.png]]
		- Request Body (POST and PUT)
			- ```axios.post('https://your-api-endpoint.com/users', user)
			- ![[Pasted image 20241028104604.png]]
	- ```/api/user/v1 and /api/user/v2
- Handling Responses
	- Promises
		- Objects that represent the eventual completion or rejection of an async operation
		- ```const myPromise = new Promise((resolve, reject) => {
			    let success = true;
			    if (success) {
			        resolve("Operation successful!");
			    } else {
			        reject("Operation failed!");
				}
		});
		myPromise.then(result => {
		    console.log(result); // Logs: "Operation successful!"
		}).catch(error => {
		    console.error(error); // Logs: "Operation failed!"
	- Async/Await (Built on top of promises)
		- ```async function fetchData() {
		    try {
		        let response = await fetch('/api/data');
		        let data = await response.json();
		        console.log(data);
		    } catch (error) {
		        console.error('Error:', error);
		    }