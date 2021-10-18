## Changing names, modid etc.

By default, the mod is called ``examplemod``.
This needs to be changed of course. \
Open the file named ``gradle.properties``.
Change ``mod_author=yourname`` to your nickname/domain.
Change ``mod_id=examplemod`` to a unique, all lowercase, no spaces, no special characters, word.

The mod_id also needs to be changed inside your ``mods.toml`` and ``ExampleMod.java``. \
Go to ``src/main/resources/META-INF/mods.toml`` and change ``modId="examplemod"`` to the same word that you've entered in ``gradle.properties``.

Now we need to change the package names.
If you are using IntelliJ IDEA, then right-click on ``com.example.examplemod``, click Refactor > Rename... and change it to ``com.yourname.modid``. \
Inside these packages you've just renamed there should be a file called ``ExampleMod.java``, this is your main class.
Right-click on it, Refactor > Rename... and rename it to your modid.
If your modid is for example ``extremeguns`` then I recommend naming your main class ``ExtremeGuns`` or ``ExtremeGunsMod``.

Now open your main class and go to this line:
````java
public static final String MODID = "examplemod";
````
...and rename ``examplemod`` to your modid.

**mod_id overview:** \
Your mod_id should now be the same in the following places:
* ``gradle.properties``
* ``mods.toml``
* ``YourMainModClass.java``
