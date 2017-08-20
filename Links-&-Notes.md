### OSGI
http://www.vogella.com/tutorials/OSGi/article.html
> OSGi prevents access to classes without a defined dependency and throws a ClassNotFoundException  

...with the exception of the packages in the JRE.  

> If you add a dependency to your manifest file, the Eclipse IDE automatically adds the corresponding JAR file to your project classpath.  

> In case several plug-ins exist which can satisfy the dependency, the plug-in with the highest valid version is used. If the versions are the same, the plug-in with the lowest unique identifier (ID) is used. Every plug-in gets this ID assigned by the framework during the installation.  

> All packages which are not explicitly exported are not visible to other plug-ins.  

> Each plug-in has its own classloader. Access to restricted classes is not possible without using reflection.  

...that is, using reflection is a loop-hole in OSGi's modular contract and should not be done.

