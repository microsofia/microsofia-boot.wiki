**microsofia-boot** allows to achieve [continuous delivery](https://continuousdelivery.com/). 

Once your application composed of several Maven projects is ready and deployed to the Maven repository, it is very easy to start it. 

No need to do extra steps or to script the deployment. You just have to run **microsofia-boot** which will do the following:

   * given a settings file that looks like the Maven one, it will download the newly updated artifacts

   * it will build a graph of classloader that follows the graph of artifact dependencies

   * it will load the requested class and invoke the static main method

Your development ecosystem is closer to the production, just compile, deploy and restart the production.