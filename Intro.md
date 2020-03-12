In this wiki, you will only found how to create a Bauble Item if you want to learn more about the API check the repository. (I'm lazy) 

* [BaubleTypes](https://github.com/lazyMods/Baubles/wiki/BaubleTypes)
* [IBauble](https://github.com/lazyMods/Baubles/wiki/IBauble)
* [Create Bauble Item](https://github.com/lazyMods/Baubles/wiki/Create-Bauble-Item)

### Add Baubles to your workspace

* Remote Repo: (Check releases to get the tag)

```
repositories {
   maven { 
      url 'https://jitpack.io' 
   }
}

dependencies {
   compile 'com.github.lazyMods:Baubles:<CurrentReleaseTag>'
}
```

* Local lib

1. Go to releases and download baubles-...-api.jar
2. Create a folder called lib and move the .jar file to it.

```
repositories {
    flatDir {
        dirs 'lib'
    }
}

dependencies {
   compile name: 'baubles-<version>-1.14.4-api'
}
```