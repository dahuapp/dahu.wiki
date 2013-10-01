## Architecture ##

### Two main products ###

DahuApp is mainly divided into two products : the editor and the viewer. The editor is the part that allows a user to create a presentation and generate it into an intermediate format that will only be read by the viewer, in order to see the tutorial.

### Languages ###

The application uses different languages that interact with each other at different levels. The languages used in DahuApp are the following :
* JavaScript : main language of the application. The core of DahuApp is written in JavaScript, which handles all the events.
* HTML/CSS : the data of the editor's interface are described in HTML/CSS. The generated code of a presentation is also written in HTML, with a CSS.
* JavaFX : the side of the editor which interacts with the user's machine is written in Java (the displaying of a window and the drivers, e.g. to write an image file or read the content of a file). The editor application is loaded into a JavaFX webview. The viewer doesn't interact at all with Java.
* JSON : we have chosen this data description language as intermediate format for DahuApp presentations.

### Working with Netbeans ###

You need Netbeans >= 7.3.1 (or you may encounter [this bug](https://netbeans.org/bugzilla/show_bug.cgi?id=221893#c6) that prevents launching the editor for some obscure CssToBin reasons.

Install the gradle plugin (tools -> plugins -> available plugins).