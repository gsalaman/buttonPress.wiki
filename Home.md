# Logistics
Libraries live in the "libraries" folder under wherever you store your sketches.  
###
The .h file is the header file.  This contains the external definitions for your library.  
###
The .cpp is the source file.  It contains the actual implementation of your library.  
###
In Arduino, all the filenames need to match the library directory.  For our example, we're going to make a "buttonPress" folder under libraries, and then put a buttonPress.cpp and buttonPress.h file under there.
###
The Arduino IDE doesn't really know about editing and creating libraries, so you'll need to use a different editor to edit those .cpp and .h files.


# Design concepts
You can put anything you want in the library...defines, enums, structures, functions, classes...for this example, we're going to be making a class.  

We've also got a naming convention decision to make...do we want to use camel case (eg buttonPress) or underbars (eg button_press) in our names?  Since we're doing a class, I'm going to choose camel case...seems to be more common in object-oriented programming.

## Functionality
We want our class to be able to tell the client whether a certain button was pressed.  We can have the class set up the pin in question for the user.  The first implementation will have a basic "pressed" function...if the button is being pressed, it'll return true...otherwise it'll return false.  It will only count the first "down" as a press, so if the user is holding down the button, they'll only get one true return.

# Anatomy of a class
Here's the basic format of a class.  
``    class <yourClassName>`  `
``    {`    `
``      public:  `   `
``        <yourPublicMembers>`  `
``      private:`  `
``        <yourPrivateMembers>`    `
``};`  `


# Header file protections
EVERY header file you make should have the following code:  
`#ifndef <FILENAME_H>`  
`#define <FILENAME_H>`  
`...`  
`#endif // <FILENAME_H>`  

What does this do?  This means the compiler will only define the things in the header file *once*...if it wasn't there, you'd have re-definitions of everything in the header file for each time someone included your .h...and the compiler doesn't like that. 


