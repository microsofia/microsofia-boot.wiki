**microsofia-boot** is a simple classloader that has the following features:

1. Easily embeddable. After it is built, one jar containing all its dependencies is generated

2. Uses Eclipse Aether http://www.eclipse.org/aether/ in order to: 

   * connect to Maven artifact repositories and download needed artifacts

   * resolve a given root dependency

3. Builds a graph of classloaders, loads a given class and invokes its static main method