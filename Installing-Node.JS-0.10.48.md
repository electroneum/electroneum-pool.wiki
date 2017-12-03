A lot of people are having issues getting setup and for some this seems to be getting the correct version of Node.JS installed.

Due to some of the plugins being used, the pool will only work with node.js v0.10.48 (Which is getting quite old now).

Node.JS comes as an installable package on Ubuntu and this is something that some people try to install which then causes further issues as it's not the correct version.

The easiest option we have for people to get this correct version is to first install `Node Version Manager` or `nvm`

To install `nvm`, instructions can be found in their README file on github [here](https://github.com/creationix/nvm#installation)

Once installed you can type `nvm install 0.10.48` which will install the correct version for the pool.
After this installation is complete, type `nvm use 0.10.48` to ensure that your using the newly installed version.

Double check your version using `node -v` and if it displays "Node v0.10.48" your ready to install the pool.