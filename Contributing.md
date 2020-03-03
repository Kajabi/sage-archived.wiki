### Creating

Contributions to the Sage Design System are done by utilizing one of the many generators built to ensure that code is introduced in a simple and consistent way. Each generator will create the desired element and wire up all the necessary files to properly document it. 

### Tokens

Design tokens are the visual design atoms of the design system — specifically, they are named entities that store visual design attributes. We use them in place of hard-coded values (such as hex values for color or pixel values for spacing) in order to maintain a scalable and consistent visual system for UI development.

**Generate a Token**
```
rails generate sage_token <MY_TOKEN_NAME>
```

### Elements

Elements are the basic building blocks of the system. These pieces of UI can be used independently or combined to create more complex items called objects. 

**Generate an Element**
```
rails generate sage_element <MY_ELEMENT_NAME>
```

### Objects

**Generate a Object**
```
rails generate sage_object <MY_OBJECT_NAME>
```

### Utilities

**Generate a Utility**
```
rails generate sage_utility <MY_UTILITY_NAME>
```

### Pages

**Generate a Page**
```
rails generate sage_page <MY_PAGE_NAME>
```

*All generators in the sage design system are created in the top-level sage folder.