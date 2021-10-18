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

## Configuring the mods.toml

You've already renamed entered a modId in the mods.toml, now it's time to configure the file.
There should be lots of commented text and even more documentation can be found on the [Forge Docs](https://mcforge.readthedocs.io/en/1.16.x/gettingstarted/structuring/#the-modstoml-file).

**license** \
If you are making a Gun Mod / Obfuscate add-on you should be using the [GNU General Public License v3.0](https://choosealicense.com/licenses/gpl-3.0/) license.
One of the license requirements is that your mod *has* to be open-source.

**issueTrackerURL** \
Enter a link to a place where people can report bugs and issues.

**displayName** \
The displayName is the name of the mod listed in the **Mods** menu.

**[updateJSONURL](https://mcforge.readthedocs.io/en/1.16.x/gettingstarted/autoupdate/)** 

**displayURL** \
This URL can point to your website, place where people can download your mod ~~or to Never Gonna Give You Up~~.

**logoFile** \
Can point to an image inside the JAR file.

**credits** \
Place to thank contributors and stuff.

**authors** \
The name(s) of the mod author(s).

**description** \
A fancy description.

Also make sure to replace ``examplemod`` in the follow blocks:
````toml
[[dependencies.examplemod]]

[modproperties.examplemod]
````

### mods.toml: Catalogue and Configured
MrCrayfish has made it possible to add optional support for both Catalogue and Configured. \
Documentation on how to change the icon/background can be found in the example mod's default mods.toml.

###### Documentation is still a work in progress!
