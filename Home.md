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

    users = examples(User.class){
         User("Larry",  "Byrk"),
         User("Andrew",  "Thom"),
    }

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

