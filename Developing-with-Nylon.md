## 1. Setup
Merge these into your `build.gradle` file to add a dependency on Nylon.\
Nylon requires certain [Polymer](https://polymer.pb4.eu/) modules aswell, which are included here.
```groovy
repositories {
    maven { url "https://api.modrinth.com/maven" } // Nylon
    maven { url 'https://maven.nucleoid.xyz' } // Polymer
}

dependencies {
    modImplementation "maven.modrinth:nylon:[NYLON_VERSION]"

    modImplementation "eu.pb4:polymer-core:[POLYMER_VERSION]"
    modImplementation "eu.pb4:polymer-networking:[POLYMER_VERSION]"
    modImplementation "eu.pb4:polymer-resource-pack:[POLYMER_VERSION]"
    modImplementation "eu.pb4:polymer-virtual-entity:[POLYMER_VERSION]"

    // Useful for automatically handling resourcepacks in dev environment, but not required.
    modRuntimeOnly "eu.pb4:polymer-autohost:[POLYMER_VERSION]"
}
```
It is important to make sure these dependencies are available at runtime.\
You can do this by either adding these modules to your dependencies in `fabric.mod.json`, or by including them in your jar file as Jar-in-Jar.
```json
"nylon": "*",
"polymer-core": "*",
"polymer-networking": "*",
"polymer-virtual-entity": "*",
"polymer-resource-pack": "*"
```

## 2. Creating a model
To create a model Nylon can use, you will first need to install [Blockbench](https://www.blockbench.net/) and the [Animated Java Blockbench Plugin](https://github.com/Animated-Java/animated-java#how-to-install).\
When Blockbench is setup, create a new `Animated Java Rig`, fill in the necessary options and set the exporter to `JSON Exporter`.\
From there you can create the model. If you aren't familiar with Animated Java yet, you can find their documentation [here](https://animated-java.dev/docs/home).

Once you have finished the model, you can export it via the Animated Java menu with `Export Project`.\
This will produce a .json file and the files for the resourcepack.

## 3. Adding the model to mod resources
To make the model available ingame, it needs to be included in your mod's resources folder.\
Models in mod resources are referenced by identifier, in format `namespace:path`.
1. Add the exported `.json` file - the model - to `/resources/ajmodels/<namespace>/<path>.json`. This is the file that will be parsed by Nylon on the server.
2. Add the `assets/animated_java` folder from the exported resourcepack to `/resources/assets`. These files will be used by the client to load your models and textures. You may note that the resourcepack also has a `minecraft` folder, which Animated Java uses to assign certain items with custom model data to custom models. With Polymer this isn't needed, as it will handle these automatically, with better mod compatibility.

An example of how to add your model to mod resources can be found in the [Nylon Test Mod](https://github.com/Provim-Gaming/nylon/tree/main/src/test/resources).