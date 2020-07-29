# Maven <a name="maven"></a>

In order to use the ChatItems plugin with Maven, add the Jitpack.io repository and the ChatItems dependency to your `pom.xml`

```xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
<dependency>
	<groupId>com.github.Sven65</groupId>
	<artifactId>ChatItem</artifactId>
	<version>1.0.8</version>
</dependency>
```

# Gradle <a name="gradle"></a>


In order to use the ChatItems plugin with Maven, add the Jitpack.io repository and the ChatItems dependency to your `build.gradle`

```gradle
repositories {
	...
	maven { url 'https://jitpack.io' }
}

dependencies {
	implementation 'com.github.Sven65:ChatItem:1.0.8'
}
```