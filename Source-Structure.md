The source directory is what holds all of the source code that generates the final template. This details the supported folders and what to put where.

While it is common practice to make a `src` folder the root of your source files, this is not required. The source folder just needs to be specified in the `--source` attribute when you run `youi-template.jar`. However, this document will assume the root source folder is `src`.

* `src`: The top-level folder for all source code
  * `assets`: Folder containing all pre-compiled assets. The contents of this folder are simply copied verbatum into the destination. This is useful for JavaScript files, CSS files, Images, etc.
  * `less`: Folder containing LESS files to be compiled. These will be automatically compiled and placed in the `css` folder during compilation. Only `.less` files contained at the top-level of this folder are compiled. Sub-folders are ignored except as referenced from within top-level `.less` files.
  * `pages`: Folder containing the main pages that make up the site. These will likely include partial pages, but they represent the navigable pages the make up the site.
  * `partials`: Folder containing partial pages included from pages.