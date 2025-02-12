When creating a website with Zeta, it's recommended to start your project with [Zeta Boilerplate](https://github.com/Xyna-Factory/xyna-zeta/wiki/Boilerplate). Among other things, this will give you a set of scripts to create a delivery build to be used in productive environments.

## Using gruntfile.js to create delivery builds
To create a delivery build to be used for production, you have to switch to the directory _zeta-boilerplate\script_ (**not** [...]\impl as you would use for local builds) and call
```bash
[…]\zeta-boilerplate\script> npm run release
```

This will run the task _release_ in _gruntfile.js_, which does not only build the GUI, create a WAR file that is ready for delivery and installation. To achieve this, the grunt consists of the following sub-tasks:

* Deleting the previous build/release
* Creating a new build by calling npm run release in impl
* Setting the baseurl and title
* Adding the copyright header
* Compressing the release into a WAR file