***Note:** this only applies to code written in the `/client` folder*

### Getting Started
Refer to the Readme located in the `/client` folder for instructions

### Framework? Framework! Framework.
There are a couple frameworks we could use to get started: Gatsby, Create React App, NextJS. 
- Gatsby doesn't fit with dynamic content like our Reddit clone will have, so that's out.
- Not only does NextJS give us everything that CRA can, but they also offer performance improvements and SEO opportunities, so it seems like the obvious choice. 

### Icons
I've added Font Awesome icons and the React component library to use them. If you need an icon, follow the two steps in `/utils/icons.js` and use them like [this](https://www.npmjs.com/package/react-fontawesome#examples).

### SASS Styles
I've added [SASS](https://sass-lang.com/). I've already added Reddit's color palette and their variables `ex) $orange` are available in any `.scss` file. You can see those in the `/sass/_variable.scss` file.

We can add further variables as the project grows and looming decisions are made.

Page styles should be kept in the `/styles` folder, whereas component specific styles should be kept next to them. 

### Code Formatter and Linting
If you don't know already, code formatters help keep code consistency across many developers. I've included a [Prettier](https://prettier.io/) file with many defaults set to override any formatters you might have running. If you're opposed to any of the settings, we can discuss changing them.

Furthermore, I've added the ESlint Airbnb style guide that we agreed on.

Lastly, I suggest installing ESlint and Prettier (as extensions) on your IDE. The ESlint warning or errors are beneficial to learning best practices, so I would make sure you install that for sure. It's not necessary to get Prettier (next header), but it sure is nice to have.

### What are these pre-commit hooks in my `package.json`? 
Consider you don't install Prettier.

When you make a commit, your code is not formatted. This will automatically format your files if they need it, so the codebase is consistent.

If you run into any problems, let me know.

### Folder Structure
When our components start getting built, things will inevitability get a little messy. I've gone through a couple different structures on small and large projects, and found one I reallllly enjoy (*I like things clean and organized*). You can read the article explaining it [here](https://medium.com/@Charles_Stover/optimal-file-structure-for-react-applications-f3e35ad0a145) and see it in action in a past project of mine [here](https://github.com/dastrong/ESLintheROK-front/tree/master/src/components).

### Coding Guide
- Don't override the Prettier settings without consulting everyone.
- Use comments, *when needed*. Use common sense when determining what actually needs them.
	- `// Hello` 
	- `/* World */`
- When you have a bunch of `import` statements at the top of your component, do the following best practices:
	- `import React from 'react'` - *at the top*
	- `import` - *any other packages here (**alphabetically**)* 
	  - *If you're importing more than 5 things above or below, add a space here*
	- `import` - *reusable components here*
	- `import` - *stylesheets here*