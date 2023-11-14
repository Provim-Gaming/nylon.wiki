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
Finally, make sure to add this in your mod initializer to tell Polymer to add your mods resource assets to the resourcepack.
```java
PolymerResourcePackUtils.addModAssets("[YOUR_MOD_ID]");
PolymerResourcePackUtils.markAsRequired();
```

## 2. Creating a model
To create a model Nylon can use, you will first need to install [Blockbench](https://www.blockbench.net/) and the [Animated Java Blockbench Plugin](https://github.com/Animated-Java/animated-java#how-to-install).\
Once finished, create a new `Animated Java Rig`, fill in the required options and set the exporter to `JSON Exporter`.\
From there you can create the model. If you aren't familiar with Animated Java yet, you can find their documentation [here](https://animated-java.dev/docs/home).

Once you have finished the model, you can export it via the Animated Java menu with `Export Project`.\
This will produce a .json file and the files for the resourcepack.

## 3. Adding the model to mod resources
To make the model available ingame, it needs to be included in your mod's resources folder.\
Models in mod resources are referenced by identifier, in format `namespace:path`.
1. Add the exported `.json` file - the model - to `/resources/ajmodels/<namespace>/<path>.json`. This is the file that will be parsed by Nylon on the server.
2. Add the `assets/animated_java` folder from the exported resourcepack to `/resources/assets`. These files will be used by the client to load your models and textures. You may note that the resourcepack also has a `minecraft` folder, which Animated Java uses to assign certain items with custom model data to custom models. With Polymer this isn't needed, as it will handle these automatically, with better mod compatibility.

An example of how to add your model to mod resources can be found in the [Nylon Test Mod](https://github.com/Provim-Gaming/nylon/tree/main/src/test/resources).

## 4. Using the model
To parse a model file by identifier into the game, you can use the utility methods in the `AjLoader` class.\
Models required in mods should be retrieved by ID, but its also possible to load files from the server.\
Note that these models are **not** cached by Nylon. They are safe to reuse and you should cache them yourself.
```java
public static final AjModel MODEL_FROM_ID = AjLoader.require(new ResourceLocation("namespace", "path"));
public static final AjModel MODEL_FROM_FILEPATH = AjLoader.require("config/models/example.json");
```
These AjModels can be used with Nylon's custom implementations of Polymer's ElementHolder.\
Anything extending `AbstractAjHolder` supports it.

### 4.1 Using the model: Entity Attachments
Nylon has a lot of built-in support for using models attached to entities.\
Writing a custom entity with model works mostly the same as writing one normally.\
You just have to implement `AjEntity` and initialize a `EntityHolder` in the constructor with the model.

Here's a simplified example of [this](https://github.com/Provim-Gaming/nylon/blob/main/src/test/java/org/provim/nylontest/entities/RedstoneGolem.java) in the Nylon Test Mod. Note that you will also have to [register](https://github.com/Provim-Gaming/nylon/blob/main/src/test/java/org/provim/nylontest/registries/MobRegistry.java) custom mobs.

```java
public class RedstoneGolem extends Monster implements AjEntity {
    public static final ResourceLocation ID = new ResourceLocation("provim", "redstone_golem");
    public static final AjModel MODEL = AjLoader.require(ID);
    private final EntityHolder<RedstoneGolem> holder;

    public RedstoneGolem(EntityType<? extends Monster> type, Level level) {
        super(type, level);

        // Creates model holder with out of the box support for most LivingEntity features.
        // Note that it is always possible to write your own or override some of their methods.
        this.holder = new LivingEntityHolder<>(this, MODEL);

        // Attaches the holder to this entity in Polymer.
        // Make sure that ticking is enabled, as it is required for model updates.
        EntityAttachment.ofTicking(this.holder, this);
    }

    @Override
    public EntityHolder<RedstoneGolem> getHolder() {
        return this.holder;
    }
}
```

### 4.2 Using the model: Other Attachments
While Nylon is mostly targeted on entities, it is possible to attach model holders to other things.\
Polymer provides a few of its own other attachments, like ChunkAttachment and BlockBoundAttachment.\
You can attach your model holder to all of these aswell.

### 4.3 Using the model: Variants and Animations
One thing Nylon can't automatically do for you is decide when certain animations or variants should be used.\
To do this, every holder provides an `Animator` and `VariantController`, which can for example be used like this:

```java
public static void testAnimationAndVariant(AjHolder holder) {
    Animator animator = holder.getAnimator();

    // Completely stops the animation named 'idle'.
    animator.stopAnimation("idle");

    // Pauses the animation named 'walk'.
    animator.pauseAnimation("walk");

    // Plays the melee animation with priority 10.
    animator.playAnimation("melee", 10); 

    VariantController controller = holder.getVariantController();

    // Sets the variant to the variant named 'hurt' if the current variant is default.
    if (controller.isDefaultVariant()) {
        controller.setVariant("hurt");
    }
}
```