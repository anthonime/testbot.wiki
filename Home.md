Welcome to the testbot wiki!

# Study 1

The language allows the dev to define:
* **elements**: definition of well identified elements in the webapp and how to find them, how they are hierarchically organized (potentially extends the assertion on that level using other frameworks, like ?)
* **state**: a set of elements in the UI, that have a business meaning. States may be tied to business objects. (`loggedIn`, `loggedAs(user)`, `orderDetails(order)`, `listOfOrders`). This is the core and powerful part of the framework. 
* **business objects**: data, models, entities that are meaningful for the business, (e.g: user, order, etc...), that appear in the UI.
* **transitions** (actions, intentions, etc.): the set of actions a user should do to change the **state**, or to read, modify & create **business objects**. A transition should be express in terms of meaningful business case (`createOrder(orderIntention)`, `signInAs(user)`)

## Elements

Definition of well identified elements in the webapp and how to find them, how they are hierarchically organized (potentially extends the assertion on that level using other frameworks, like ?)
e.g: we define LOGIN_FORM to be an element with a given id and 4 children elements, ordered as declared. 
     
    loginForm = element('#login_form') {
         email: input, 
         password: input,
         submit: button,
         forgotPassword: button
    }

e.g: we define a header bar that contains 3 buttons, it does not means all the button are all displayed in the same time, it only means that all those buttons may be visible under the headerBar under certain circumstances.

    headerBar = element('header.navbar'){
         signin: button,
         signup: button,
         signout: button,
         username: text,
         userphoto: img
    }


## States

a set of elements in the UI, that have a business meaning. States may be tied to business objects.
e.g: we define a 'loggedIn' state in which some elements of the header bar are visible or not

    loggedIn= state() {
       unvisible(loginForm)
       unvisible(headerBar.signin, headerBar.signup)
       visible(headerBar.signout, headerBar.username, headerBar.img)
    }


e.g: we define a 'loggedAs(user)' state that extends the 'loggedIn' state, based on the business object 'user':
 
    loggedAs = state(loggedIn) { User user -> 
       headerBar.username = "${user.firstName} ${user.lastName}" 
    }


e.g: we show here a more concise example to define a state based on the presence and visibility of elements
 
    notloggedin = state() {
       loginForm,
       headerBar(){
           signin, signup, -signout, -username, -userphoto
       }
    }

DIRECT vs TRANSITIONAL 
- some states can be reach directly by URL : (ex: wikipedia pages, etc...)
- some other needs some fine set of actions to reach the state (ex: logged in GMail)

ROOT STATE / IMPLCIT 
the root state is implicitely defined as a DIRECT state pointing to the application root environment URL

Having defining elements together with states, the bot, starting from a URL, automatically infer the activated states by introspecting the UI:
* e.g : if the loginForm is displayed && if the headerBar shows only the signin & signup buttons, then the state `notloggedin` is active.
* e.g : if the loginForm is not visible, && if the headerBar shows the signout buttons, with the username and userphoto, then the state `loggedin` is active. If the state loggedin is active, and if the username text contains "Larry Byrk", then the state loggedAs(user) is active with a user object instanciated with the firstName="Larry" and lastName="Byrk"

## Business objects

You can define model & entites as regular java/groovy classes, enums and with examples of those:
`java  
    class User {
        firstName
        lastName
    }
`
You can then define examples (instances) of your classes, in a gherkin style: 
FIXME: how to use Gherkin to create examples ?
`java  

    users = examples(User.class){
         User("Larry",  "Byrk"),
         User("Andrew",  "Thom"),
    }
`

Or may define the complete sets of all possible instances (like an enum):
`java  
   users = enumeration(User.class) {
         ...
   }
`

Partial VS Complete: 
the bot inspect the current UI state, and extract business objects from elements. The extracted objects may be partially defined because the UI shows only a subset of the information of the entity. The bot is able to retrieve the complete definition of the object, if the partial object match one of the examples that he knows. 
Note: a userdefined object cannot be partial!

Examples vs enumerations (some vs all): 
the complete list of examples can be defined (enumeration) or only some of them (examples)


Collections of objects: 
- inferred from ui (defined by the system)
- defined by dev (some vs all) userdefined

Definition of objects:
- the definition of an object is a collection of property names
- each property has a type which can be:
-- string (default)
-- boolean 
-- number
-- an object reference
-- a map (mostly equivalent to object refence)
-- a list (of all other properties)


The process of the bot extracting business objects from the UI is called "data gathering". It suppose elements/states to be correctly defined to populate & recognize objects.
The process of the bot trying to identify extracted objects with a well known entity is "data identification".
"gathering" => a set of partial objects G
for each g in G, g => identification => I(g)
if(Ig = 0) => new entity (only valid if collection of examples), if enumeration => FAULT (the UI shows an unknown object => dev action: define it, or solve the bug)
if(Ig = 1) => well known entity found: if Ig complete, done! if Ig partial, => merge (g & Ig(1));
if(Ig > 1) => ambiguous => FAULT ? (we need to better describe which info can be extracted from UI to gather objects)
 



 

Knowing examples of entities, states & elements, the bot can provide to you the current state, in terms of business objects, of a given URL: 
FIXME: exemple

## Transitions 

Now, a crucial part: how to express the way the bot (or the user) can change the state of the application ?
You may want to define how to enter the loggedIn state like this: 

    logIn = transition(notLoggedIn, loggedAs) { user -> 
          in loginForm {
               email << user.email
               password << user.password
               submit() //alias for submit.click()
          }
    }

This could be rephrased by:
- there is a possible use case, when the user is notLoggedIn (i.e the loginForm is visible, as per the state notLoggedIn)
- to enter the user email & password in the corresponding fields & to click on the submit button
- which should lead to a loggedAs state, i.e presence of the user name & photo in the header bar

And here is another one:

    logOut = transition(loggedIn, notLoggedIn) {
          in headerBar {
               signout()
          }
    }
    

This could be rephrased by:
- there is a possible use case, when the user is loggedIn
- to click in the signout button in the headerBar
- which should lead to a notLoggedIn state, i.e presence of the loginForm and absence of user name & photo

Having defined  together with example users, the bot will automatically apply the transition to all users,
and verify the states are correct, for each users. 


## Reporting        

You will have this auto generated scenarios with those reports: 
Given 

## Business rules


* verification of the states
* elements (graphical)
* prerequisite
* scenario to change the state
* URLs leading to states
* transitions to URLs
e.g:

