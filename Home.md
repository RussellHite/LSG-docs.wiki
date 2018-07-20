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
1. Connect sample data to app:
   1. Under Project > Settings > Select Runtime Tab
   1. Click on the select button next to "After Runtime"
   1. Select Microflow ASU_StubData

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

> **IMPORTANT: If you don’t set up Categories and Subcategories your style items will NOT display**

### Categories
1. Click on the style guide editor dropdown on the top right and select “Edit Categories”.
1. For each new Category you create the title is required, as it will serve as the primary navigation in your app. _SUGGESTION: If you are having trouble thinking of how organize your style item. Here are 4 starting categories to get you started: _
   1. **Functional Patterns**:  These are UX patterns that showcase the functionality of your application. This can be as complex as a wizard or as simple as a button.
   1. **Perceptual Patterns**:  These patterns are the glue that hold the functional patterns together. They include the colors, typography and spacing
   1. **Page Anatomy**: These items help give your developers guidelines on how to construct different types of pages.
   1. **CSS Classes**: This last category is a less visual than others but will help your developers use these classes to style your application with out the use of inline-styles
1. Create all Categories first before creating sub categories. You may need to refresh the page to see the category display as a nav item. _NOTE: don’t worry about the order you can reorder once they are created._

### Subcategories
NOTE: Every style item has to be linked to a subcategory to display.
1.	After you create a Category go back to the Categories page and double click the category under which you would like to create a sub category.
2.	Click the new button under the sub categories header.
3.	Fill in the name, optional description, and change the category it falls under if you want.

### Create Style Items
This section is where you will be spending most of your time.
#### New Item:
1. Click on the style guide editor dropdown on the top right and select “Add/Edit Styles”.
1. Click New button under All Style Items header
1. **New Item Wizard Step 1**: Give your new style item a name. When the Living Style Guide is in use this is the name your team can searched for.
1. **New Item Wizard Step 2**: Describe this item in terms that would be most beneficial for your development team. On this page you can also add quick bullet points of when it is best to use this item and tips when it’s best not to use this item.
1. **New Item Wizard Step 3**: (Optional) Although optional, this step helps defines how to use this style item. If the item is a building block from your UI Resources module you can add the path here or if it is implemented with a class that can be added to the class field. If the item is made up of multiple modeler widgets or building blocks you may want to consider creating one or more sub items that detail how to recreate this item in the modeler. For each building step there is are fields for title, description, classes, and an image ( a screenshot of the modeler works great here.)
1. **New Item Wizard Step 4**: The last page determines how this item will be displayed to your users. 
    1. Select which category and subcategory this item should fall under. _IMPORTANT: you must define the category and sub category in order for your item to display in the Guide._
    1. Define how you want your item to be displayed by clicking one of the buttons. The preview area shows how it will display in the Guide. 
    1. For certain items that don’t require data, like buttons or headers you can select to show those items directly, by selecting HTML Render. For the HMTL render to work properly you need to use a class in step 3. 
    1. To display what the items look like in your running app click large or small image button.  And then you can upload a screenshot or mockup of the item.

### Customizations:
As this is a module it is as easy as developing in Mendix to customize it to match your needs. Below is a list of actions you may want to do:
* Add security roles to your app. By default the LSG module has only anonymous user role setup.
* Customize the styling of the LSG module. All the styles are placed inline in a HTML Snippet widget called: SNP_LSGStyle. For easier editing it is recommended to integrate this as a SASS partial in your theme.
* By default the LSG module has two generic layouts. Once you import your theme or UI Resources you may want to consider adjusting them to match your other application’s layouts.




