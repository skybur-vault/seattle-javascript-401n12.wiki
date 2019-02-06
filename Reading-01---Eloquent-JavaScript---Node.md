* The require() method we use to set up our application is a part of Node. Node takes the string passed in to require() and uses it to locate a file where the module's data is stored. If a path is not entered into require(), Node assumes you are specifying a built-in or installed Node module and will locate that file in the node_modules folder.

* **Yarn** is another registry similar to NPM that contains JS modules with a slightly different interface and installation strategy.

**Node Package Manager (NPM):**

* The NPM is installed as a part of Node and allows installation of JS modules from NPM's vast catalog. Any packages/modules installed by NPM are saved in a node_modules directory within your working directory.
* 'npm init' initializes the set up of an application you are developing and will create a package.json and package-lock.json file that keeps track of the installed  modules that your application depends on to run. When someone downloads your app later, they can run 'npm install' and it will check the package.json file for required modules and then install them. It also tracks the version number of the modules you have installed since each module is developed independently.

**Version Numbers:**
* ^2.3.0
* The carrot '^' is added when an application is compatible with any version above the stated version but below the next compatibility breaking version. In this case, anything between 2.3.0 and 3.0.0.
* The first number indicates compatibility with over versions that share the same first number. When an update breaks compatibility with previous versions, this number is incremented.
* The second number indicates an update that has added features or other functionality.