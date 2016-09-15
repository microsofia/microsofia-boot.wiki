The configuration file is inspired by [Maven settings file](https://maven.apache.org/settings.html)

```
<settings>
  <!-- Local Maven repository where the artifacts will be downloaded -->
  <localRepository>d:\.m2</localRepository>
  
  <!-- 
   | Default: false
  <offline>false</offline>
  -->
  
  <!-- Root artifact that will be used to create the graph of artifacts.
       The graph of artifacts should contain the class that contains the static main method that you want to invoke
   -->
  <dependency>
  	<groupId>microsofia</groupId>
	<artifactId>sample</artifactId>
	<version>1.0</version>
  </dependency>

  <!-- List of proxies. Only one should be active -->
  <proxies>
	<proxy>
		<active>true</active>
		<protocol>http</protocol>
		<host>proxy</host>
		<port>1111</port>
	</proxy>
  </proxies>

  <!-- List of mirrors -->
  <mirrors>
	 <mirror>
         <id>amirror</id>
         <mirrorOf>centraltt</mirrorOf>
         <url>http://mvenrepomirror/</url>
    </mirror>
  </mirrors>
  
  <!-- List of repositories -->
  <repositories>
	<repository>
	    <id>mvenrepo</id>
	    <url>http://mvnrepository</url>
	    <releases><enabled>true</enabled></releases>
	    <snapshots><enabled>true</enabled></snapshots>
	</repository>
    </repositories>
</settings>

```