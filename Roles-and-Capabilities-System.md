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

Roles have a collection of capabilities. A way to describe roles and its capabilities would be using sentences of the form - "a <role> user can <capability>"
for instance, 
* an administrator user can delete search item
* an editor user can edit search item

We implement the difference in behaviour of a feature based on the user's role at a component level.
Every component will have an associated capablities file.

For example a component <SearchResultItemCard/> will have SearchResultItemCard.js file that contains the React Component. it will also have an associated SearchResultItemCard.capabilities.js file. This capabilities file will expose capabilities in the form of functions that take the user's role as an input and return true or false. For example : 

```
function userCanDeleteItem(){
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
note : this.role refers to the user's role and it should be fetched from the redux store.
we need to have an associated redux action called SET_USER and GET_USER that will help us set and get a user's properties upon login.
The user object will look something like
```
user: {
   id : 'asdf-asdf-2343-asdf',
   role : 'editor',
   team : 'fact check team delhi'
}
```

using the various functions in the capabilities file, we should be able to hide or disable various UI elements.

I have taken inspiration liberally with Wordpress on this. Feel free to read up on this if you wish
more here [wordpress doc](https://wordpress.org/support/article/roles-and-capabilities/)