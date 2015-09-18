## Setup

> npm install donejs -g

> donejs init 

> donejs develop

3. Add bootstrap

   A. npm install bootstrap --save
   
   B. `<can-import from="bootstrap/......!">`

   C. `<div class="container"><class ='row'>` ? Hello World

   D. Show live-reload awesomeness

4. Generate Home Component 

5. Generate chat-messages

6. Navigate between components.

	A.  Add link on homepage

	B.  Add link on chat page

	C.  route('/:page', { page: 'home' });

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