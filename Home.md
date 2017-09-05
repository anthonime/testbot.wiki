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
 
    loggedAs = state(loggedIn) { user -> 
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
    public class User {
    }
`

* verification of the states
* elements (graphical)
* prerequisite
* scenario to change the state
* URLs leading to states
* transitions to URLs
e.g:

