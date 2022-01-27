#### NOTE: This page is under construction 


Addons are an important part of LC, As an abstraction layer it is capable of loading external jars like a modloader, in this page, i'll show you how to create a simple addon.

Lets start by adding LC as a dependency to our gradle project

`build.gradle`
```groovy
plugins {
    id 'java'
}

sourceCompatibility = 16
targetCompatibility = 8

repositories {
    maven {
        url 'https://repsy.io/mvn/enderzombi102/mc'
    }
}

dependencies {
    compileOnly "com.enderzombi102:LoaderComplex-api:$lc_version"
}
```
`lc_version` is defined in the `gradle.properties`

Next on, we need a class that implements the `Addon` interface<br>
`src/main/java/org/example/ExampleAddon.java`
```java
import com.enderzombi102.loadercomplex.api.Addon;
import com.enderzombi102.loadercomplex.api.Loader;


public class ExampleAddon implements Addon {
	public void init( Loader loader ) {
		var logger = loader.getLogger("example-addon");
		logger.info("We did it bois, we got loaded!");
	}
    
	public String getAuthors() {
		return "ExampleDude";
	}

	public String getName() {
		return "ExampleAddon";
	}
} 
```


