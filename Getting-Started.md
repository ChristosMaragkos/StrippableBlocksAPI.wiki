### **Getting Started with StrippableBlocksAPI**

#### 1. **Installation**

To get started with StrippableBlocksAPI, you’ll first need to add it as a dependency in your project.

##### **Add CurseMaven to `build.gradle`**

StrippableBlocksAPI is hosted on CurseMaven, so you need to include it in your repository list:

```groovy
repositories {
    maven {
        url "https://cursemaven.com"
    }
}
```

##### **Add StrippableBlocksAPI as a Dependency**

Once CurseMaven is added, include StrippableBlocksAPI as a hard dependency in the `dependencies` section of your `build.gradle` file:

```groovy
dependencies {
    modImplementation "StrippableBlocksAPIWiki:curse_maven_snippet_here"
}
```

Replace `StrippableBlocksAPIWiki:curse_maven_snippet_here` with the CurseMaven snippet that belongs to the version of StrippableBlocksAPI that you are using, which can be found on the mod’s [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/strippableblocks-api).

#### 2. **Sync Your Project**

After adding the dependency and repositories, sync your project in your IDE (e.g., IntelliJ IDEA or Eclipse) to download StrippableBlocksAPI and its dependencies.

Once you have completed this, StrippableBlocksAPI will be ready to use in your mod and you can procceed with Usage and Integration.