## Setup

### Install donejs

> npm install donejs -g

### Create a new project

> donejs init 

### Start the donejs server

> donejs develop

## Add bootstrap and checkout live-reload

### Install bootstrap

> npm install bootstrap --save
   
### Add it to your page

```
<can-import from="bootstrap/......!">
```

### Add some HTML that uses it

```
<div class="container"><class ='row'> Hello World
```

### Show live-reload awesomeness

Make some changes and see stuff updates.  Talk about how live-reload even works on the server!!!

## Setup Basic Routing

### Generate Home Component 

### Generate chat-messages component

### Set up navigation between components.

1. Add link on homepage

  ```
  <a can-href
  ```

2. Add link on chat page

  ```
  <a can-href
  ```

3. Add routes

  ```
  route('/:page', { page: 'home' });
  ```

7. Complete the messages page

	A. Generate Message-model ... http://donechat.herokuapp.com

	B. `<message-model get-list="{}"/>` and copy template.

	C. Create messages
		a. add html, and (enter) event handler
		b. import Message model in messages.js
		c. Add send method 

8. Make it work real-time
	1.  Add configuration. (steal-socket.io?)
	2.  Add message.js model hookup.

9. Make homepage
	1.  import bit-tabs
	2.  edit HTML

	3. Fall through caching
	4. Inline caching?
	5. Server Side Rendering


10. Show off build locally.

11. Show off div-shot 
	A. Paste config in 
	B. Run `donejs deploy`
	C. Add http://donejs-chat.divshot.io to <script src and to envs.server-production.baseURL
	D. Show off 

12. NW.js and Cordova builds

	A. Install stuff

	B. Update build script

	C. Create app.html

	D. Run build 

	E. Open places ...