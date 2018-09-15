# ICP-4

## About
This is an android application with a very simple login activity and translate activity. You start off by logging in with the credentials, username: Christian  password: Skinner , and that'll redirect you to the translate activity. The user can then sort through a plethora of languages and pick the source/target language that they want to translate to. The user will then pick the languages, type the message, hit translate, and then the translation will appear below the source language message. At anytime the user can also hit the logout button to go back to be redirected to the login activity.

## Explicit vs Implicit Intent
Implicit intent: User will use this whenever they want they are not sure when they will need to call that component.
Explicit intent: User will use this whenever they know when they need to explicitly call that component.

## Do the android apps have main() 
No they do not have a main function even though it is written in Java. The onCreate method is technically used in its place from the DVM. Hidden deep within the framework is where the true main entry point is.
