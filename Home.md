# Overview
This module is for documenting the visual components/UX patterns/building blocks used in your application. This module is a way to jumpstart the creation of your app or apps living style guide. The purpose of a living style guide is to provide your team with the how, when, and where to use the various components that make up your application.

## Description
This module has built in logic for organizing and managing the visual components of your application. For each component you can easily add a description, tips and warnings on when to best use a component, a path to the location of your UI Resources building block or class name and add any building blocks that make up your visual component.

## Typical usage scenario
A Living Style Guide (LSG) helps ensure that your visual components are being built consistently across your application. For instance if you have two developers each working on a different wizards in an application the LSG can give details on how that wizard should be built in the modeler.

## Features and Limitations
* Create and manage your organizational categories and subcategories. 
* Add details about your application’s UX audience. 
* Easy to search for any style items. 
* Use the new style items and follow the wizard instructions to create documentation for all of your apps components. 
* This module inherits the styles of your application to automatically start to look like your app 
* Anonymous and Admin user roles defined. 
* This app does not manage your app’s theme

## Modeler Configuration
1. Install the module in your project
1. Add **LivingStyleGuide.Homepage** to your navigation
1. Set Default Home Page to **LivingStyleGuide.Homepage** 

## How to Add an app Theme to your Living Style Guide (LSG)
1. Use your own starter app and import this module. To learn more about the steps to creating your own starter app follow this link: [https://docs.mendix.com/howto/atlasui/share-company-atlas-ui-resources](https://docs.mendix.com/howto/atlasui/share-company-atlas-ui-resources)
1. Download you own UI Resources module to this app. To learn more about the steps to creating your own UI Resources module follow this link: [https://docs.mendix.com/howto/atlasui/create-company-atlas-ui-resources](https://docs.mendix.com/howto/atlasui/create-company-atlas-ui-resources)
1. Copy the styles folder from an existing application. The theme folder can be found here: YourProjectFolderName > theme > styles. Paste and overwrite the styles folder in the Living Style Guide app.

## Creating your LSG Content
* This guide is step-by-step instructions on how to create content for your LSG module. This will cover:
* Setting up the home page
* Creating and editing your apps navigation with categories and subcategories
* Creating and editing style items, this is the core content that makes up a LSG
* Customizations

### Create your LSG’s home/introduction page
1. Click on the style guide editor dropdown on the top right and select “LSG Instructions”.
1. Click the browse button for the lead image to select your app’s logo. The lead image will be used as the Living Style Guide’s app logo in the top right and on the homepage.
1. Define up to 3 “Guide Instructions” that help explain to the end user of this LSG what the purpose of this application is and how they can get the most of it.
1. Under each Guide Instructions there is a spot for the title, description and image.

### Organizing your Guide
Create categories and subcategories to organize the items in your guide.  The categories also serve as your primary navigation and the sub nav as your secondary navigation.

> IMPORTANT: If you don’t set up Categories and Subcategories your style items will NOT display

### Categories
1. Click on the style guide editor dropdown on the top right and select “Edit Categories”.
1. For each new Category you create the title is required, as it will serve as the primary navigation in your app. _SUGGESTION: If you are having trouble thinking of how organize your style item. Here are 4 starting categories to get you started: _
1. 1. **Functional Patterns**:  These are UX patterns that showcase the functionality of your application. This can be as complex as a wizard or as simple as a button.
1. 1. **Perceptual Patterns**:  These patterns are the glue that hold the functional patterns together. They include the colors, typography and spacing
1. 1. **Page Anatomy**: These items help give your developers guidelines on how to construct different types of pages.
1. 1. **CSS Classes**: This last category is a less visual than others but will help your developers use these classes to style your application with out the use of inline-styles
1. Create all Categories first before creating sub categories. You may need to refresh the page to see the category display as a nav item. _NOTE: don’t worry about the order you can reorder once they are created._



