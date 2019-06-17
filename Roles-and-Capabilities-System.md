Roles and Capabilities system is a way to control access of a User to different app features based on the role they are assigned.

As of now shell supports the following roles :
* Super Administrator
* Administrator
* Editor
* Author
* Contributor
* Subscriber
We imagine this to be extensible as and when need arises in the future.

A user's role determines their access to a feature.
For example  an administrator can add/edit/update new users but a subscriber can only view a user's information.

We describe the change in behaviour based on the user's role on a component level.
Every component will have an associated behaviour file

For example a component <SearchResultItemCard/> will also have an associated SearchResultItemCard.behaviour.js file. This behaviour file will expose behaviours in the form of functions that take the user's role as an input and return true or false. For example : 

```
function currentUserCanDeleteItem(){
    switch(this.role){
        case "SUPER_ADMINISTRATOR":
        case "ADMINISTRATOR" : 
        case "EDITOR" :
            return true;
        case "AUTHOR":
        case "CONTRIBUTOR":
        case "SUBSCRIBER":
            return false;
    }
}
````