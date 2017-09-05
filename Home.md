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

Kwowing the state definitions, the bot can decide a state is true or false, by introspecting the UI.
e.g:
`  
    loggedin = state(header_bar, footer_bar, navigation_bar)
`
 



* verification of the states
* elements (graphical)
* prerequisite
* scenario to change the state
* URLs leading to states
* transitions to URLs
e.g:

