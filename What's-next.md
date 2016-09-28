The code of microsofia-boot is very small, it wires together Eclipse Aether and the classloading mechanism.

Unfortunately at the developement of the project, Jigsaw project is still not finalized and mature. But once it will be the case, some cleaning should be done at the level of the classloader graph to use Jigsaw modules. At that moment, the code of microsofia-boot will be even smaller :-)