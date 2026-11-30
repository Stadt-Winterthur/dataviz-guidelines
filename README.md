# Data Visualization Guidelines Stadt Winterthur

This template repository allows you to quickly get started with Catalog and publish your product documentation.

## How-To

In order to use it, click the "Use this template" button on the top right of this [Github repo page](https://github.com/interactivethings/catalog-template). This will prompt you for a new repo name and allow you to create a new Catalog repository for storing your documentation.

Once created, clone the repository to your local machine. Start adding your Markdown documentation files to the [./pages](./pages/) directory and edit the [index.html](./index.html) file to create the desired navigation structure (see the comments within the file for where and how).

This template repository contains a number of sample files and static resources (e.g. images) which you can use as a reference. These can be deleted when no longer needed.

Test your Catalog by running Live Server from Visual Studio Code as explained below.

## Development

### If you have node and npm installed

Run this in a terminal:

```
npx serve
```

### If you're in Visual Studio Code

VS Code should recommend a [live server extension](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server). Install it, then press "Go live" in the status bar on the bottom right.

## Deployment

This catalog is implemented as a static website (no build tools required). To deploy it copy all the files in this folder to a web server.

Interactive Things hosts a password-protected preview version on [Netlify](https://www.netlify.com/): 
[https://data-visualization-winterthur-docs.interactivethings.io](https://data-visualization-winterthur-docs.interactivethings.io)
