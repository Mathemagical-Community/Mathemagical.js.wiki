# Welcome to the Mathemagical.js wiki!

Right now, we're using this as a place to document the project. 

# Design principles

* **Accessibility**: It must be easy for beginner users and contributors. 
* **Interactivity**: It must be easy to make visualizations interactive!
* **Expressiveness**: It must be easy to create custom aesthetics.

# Documentation

## Using Mathemagical.js
Eventually, we plan to create user-friendly, interactive documentation with a documentation generator. While Mathemagical.js is in its prototype phase, we can use wiki documentation, which we can link to from here.

## Contributing to Mathemagical.js
We welcome contributions of all kinds, and of any size! This includes community building, helping with logo design, providing feedback, and many other things. As we get up and running, we'll provide more detailed information about these kinds of contributions here. If you'd like to be notified of project updates and opportunities like online meetups, you can fill out [our community form](https://docs.google.com/forms/d/e/1FAIpQLScmVUW9doOZlzCN7k-P5XqKIGUIx_tWplqUySZSneT7IelDKA/viewform).

We'll also have contributor documentation to make it easier to make improvements to the library. For now, the [Mathemagical prototype](https://github.com/Mathemagical-Community/Mathemagical.js/blob/main/mathemagical-prototype.js) resides in a single JavaScript file; until we set up a build process, this will make it easier for users to test out the prototype in the [p5.js web editor](https://editor.p5js.org/). 

For the future, we're considering [Vite](https://vitejs.dev/) as a replacement for much of the tooling used to develop p5.js itself. In general, our plan is to be consistent with p5 development practices, to make things easier for contributors coming from the p5 community, while staying open minded about changes that would offer significant advantages. Some adjustments are probably inevitable (e.g. there is ongoing discussion about [changing the current documentation build process](https://github.com/processing/p5.js-website/issues/1333) for p5).

## Designing Mathemagical.js

It's a good idea to check [Mathemagical's design documentation](./Design-documentation) before making changes to the interface, for two purposes:

1. To ensure that any changes take the rationale for the existing design into account.
2. To update the list of design decisions or their respective rationales.
