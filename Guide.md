## Setup

#### Install donejs

> npm install donejs -g

#### Create a new project

> donejs init 

#### Start the donejs server

> donejs develop

## Add bootstrap and checkout live-reload

#### Install bootstrap

> npm install bootstrap --save
   
#### Add it to your page

```
<can-import from="bootstrap/......!">
```

#### Add some HTML that uses it

```
<div class="container"><class ='row'> Hello World
```

#### Show live-reload awesomeness

Make some changes and see stuff updates.  Talk about how live-reload even works on the server!!!

## Setup Basic Routing

#### Generate Home Component 

#### Generate chat-messages component

#### Set up navigation between components.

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

## Complete the messages page

#### Generate Message model

`url: http://donechat.herokuapp.com`

#### Use Message model

`<message-model get-list="{}"/>` and copy template.

#### Create messages

1. add html, and (enter) event handler
2. import Message model in messages.js
3. Add send method 
4. Talk about set logic


## Make it work real-time

#### Add configuration. 

(steal-socket.io?)

#### Update Message model

Change `model/message.js` to

```

```


## Make homepage

#### Add tabs

> npm install bit-tabs --save

Import:

```
<can-import ...>
```

Add to page:

```
<bit-tabs> ....
```

#### Talk about cool stuff

1. Server Side Rendering
2. Fall through caching
3. Inline caching
4. Request combining


## Show off build locally.

#### Run build

#### Set to production.

#### Show bundles loading progressively

## Show off div-shot 

1. Paste config in 
2. Run `donejs deploy`
3. Add http://donejs-chat.divshot.io to <script src and to envs.server-production.baseURL
4. Show off 

## NW.js and Cordova builds

1. Install stuff
2. Update build script
3. Create app.html
4. Run build 
5. Open applications ...