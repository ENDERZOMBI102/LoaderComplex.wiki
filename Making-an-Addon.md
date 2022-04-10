#### NOTE: This page is under construction


Addons are an important part of LC, As an abstraction layer it is capable of loading external jars like a modloader, in this page, i'll show you how to create a simple addon.

Lets start by adding LC as a dependency to our gradle project

`build.gradle`
```groovy
plugins {
    id 'java'
}

group 'org.example'
version '1.0.0'

repositories {
    maven { url 'https://repsy.io/mvn/enderzombi102/mc' }
	maven { url 'https://libraries.minecraft.net' }
	mavenCentral()
}

dependencies {
	// utilities
	implementation "org.jetbrains:annotations:$annotations_version"
    // LC API
    compileOnly "com.enderzombi102:LoaderComplex-api:$lc_version"
}

jar {
	manifest {
		attributes(
            'LoaderComplex-AddonId': 'example-addon',
            'LoaderComplex-Version': version,
            'LoaderComplex-Main': 'org.example.ExampleAddon'
		)
	}
}
```
`lc_version` is defined in the `gradle.properties`

Next on, we need a class that implements the `Addon` interface<br>
`src/main/java/org/example/ExampleAddon.java`

```java
import com.enderzombi102.loadercomplex.api.Addon;
import com.enderzombi102.loadercomplex.api.Loader;

import java.util.HashMap;


public class ExampleAddon implements Addon {
	public void init(Loader loader) {
		var logger = loader.getLogger("example-addon");
		logger.info("We did it bois, we got loaded!");
	}

	@Override
	public String getAuthors() {
		return "ExampleDude";
	}

	@Override
	public String getName() {
		return "Example Addon";
	}

	@Override
	public Map<String, String> getLinks() {
		new HashMap<String, String>() {{
			put( "repo", "https://github.com/ExampleDude/ExampleAddon" );
		}};
	}

	@Override
	public String getDescription() {
		return "An epic example addon!";
	}
} 
```
The main entrypoint is `init(Loader loader)`, its where we would register our blocks, items and more.
