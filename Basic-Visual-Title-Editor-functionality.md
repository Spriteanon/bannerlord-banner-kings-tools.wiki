## Introduction

This page briefly summarizes how to visually create title hierarchies for Banner Kings using Vanilla Bannerlord and Calradia Expanded as an example.

*This guide is up to date for version 1.0.0 of the program.*

## Importing Vanilla files

First of all, we're going to need a couple of files, some of which (namely the localization files) are optional.
For vanilla, the individual files don't need to be manually imported, instead, it is enough to get the FULL PATH to the installation folder.
FULL PATH means essentially typing out [drive letter]:\[folder]\[folder]\[folder]
If you can find the installation folder in Windows Explorer, you can very quickly and easily get the full path by simply clicking he address bar at the top as such:

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/049b3322-fc9d-42f6-a6c4-4a09dcd368e6)

With the folder path in mind, to import all relevant vanilla files, simply open the program, then in the top right corner click "Import File".
In the windo that pops up, type or paste the folder path into the "Give FULL PATH to file:" field, as shown below, then click the text near the top of the window mentioning auto-import.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/cb608860-f1c4-4fed-beda-2a12d033949e)

If we head over to the titles menu at the top, you can see that all baronies (castles) and counties (towns) were imported. If you click on the name of one, you can also see that lordships (villages) associated with them were also imported.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/b20d9c87-9efe-41f1-ac35-4750ee62149d)

## Working with Titles in the Titles Tab

At this point, if you only want to create a custom title hierarch for Vanilla Bannerlord, then everything that needs importing has been imported and you can make a choice (a choice you can change your mind on any time with some caveats. For now, I'll explain the program's basics using Vanilla files only, however if you use extra mod files, the process is exactly the same, you just have to import a couple of extra files before getting started. Importing those extra files is relatively straightforward and will be explained at the end.

1) If you want to manually create each Duchy and Kingdom tier title, you can do so at the top of the Titles tab. Type in a name and (unique) id for your duchies and ingdoms, set the map colour (only used within this software) to something you like with the slider, then click "Add New Title".
**Important Note:** The title_id field for Kingdom tier titles ***must be*** the same as the kingdom title's IDs in game. You can loo up what each kingdom is named in the game files, for example, the Northern Empire is called simply "empire", while Western Empire and Southern Empire are "empire_w" and "empire_s" respectively.
The "Title Name" field for Kingdoms is only there for the sake of being able to set things as more readable, if working with a mod where the id of kingdoms in the game files is hard to identify with what they are for whatever reason.

2) You can simply **Right Click** the button next to "Automatic", though as the button warns, this does reset everything that is above County tier, so if you plan on making any manual adjustments (which is the purpose of this program), you should only click that button once, after everything you need had been imported. You can click it as many times as you want, but it will reset any progress essentially.

The Automatic function will create a new Duchy for every single County, and auto-assign that County to said duchy.
It will also find the nearest County of the same Kingdom to each Barony and assign that Barony to be the vassal of said County.
This essentially creates a rough and ready title hierarchy that could be exported via the ery straight forward Export File menu in the top right, but isn't particularily fleshed out.

To give an example, pressing the button with vanilla, will produce these results:

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/bebecc87-57d6-4152-a676-1e89fe4ecf64)

Before we move onto the *Visual* side of the Visual Title Editor, let's briefly summarize the functions of the Titles menu, as the hierarchy can be fully managed and assembled inside it.

When you click a title's name, it will expand to show you all relevant information that can be useful to you, such as their owner, what colour they will appear in the map tab, who their vassals are (if any), etc. You might notice if you follow step by step that the only titles with a non-black map colour are the Kingdoms. This is because for using the Titles tab to create the full hierarchy without touching the Map tab (which is entirely possible), obviously Map Colour is not neccessary, so the colours aren't generated until beginning to use that tab as explained in the next major section. Don't worry though, the colours will be set automatically and retroactively later if you do use the Map.
"Edit Title" appears next to the name of every Duchy and Kingdom level title. Clicking it essentially changes the Manual title creation section at the top of the Titles tab by filling in what's already part of the title's data. You can customize the displayed name (which in the case of Duchies is how they will appear in game, but for Kingdoms are only for this program as mentioned above), their ID (which ***must*** be unique), their colour (via the drag bar), and finally, if they are a Kingdom tier title, you can set what kind of Contract (Government Type in CK terms) you want the given kingdom to have.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/59fb4ede-af00-402f-8e35-4bccbc42a5eb)


If a title is the vassal of another title, you can click "Remove Vassal" next to its name, and it will remove it from the title it is a vassal to (this cannot be done for Lordships, as Villages are hardcoded in Bannerlord to belong to a specific Town (County) or Castle (Baron)).
If there is a title of Duchy tier or lower that doesn't have a liege title, you'll see "Vassalize" next to their name as such:

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/90041f55-54f1-4bce-9998-12394debdf42)

Clicking that, all titles one tier higher will receive an "Add Vassal" button, which when pressed will automatically add the previously selected liege-less title as their vassal.
Alternatively, you can click "Cancel Vassalization" next to the highlighted title, to cancel the process for the time being.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/1eb5d879-27db-404b-939b-83f9f9c0d32f)

### Important Cleanup

Finally, the only things you must look out for, is that each title must have an NPC owner set, and there should be no Empty Titles. Empty Title means a Duchy or a Kingdom that has no real Counties or Baronies attached to it. These can be easily removed by clicking the "Purge Empty" button.
As for titles that have no owners set, for the time being this can only happen if you manually create a title, and the program will warn of it as such:

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/87310e2a-39b4-4eba-b7f2-f3654a462776)

At the moment of writing this, the only way to give a title an owner within the program, is to give the title a vassal title that is owned by the desired owner, and then click "Set as Liege Title's Owner" next to that title's De Jure Owner.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/7acf40d9-ea63-4d5c-b136-514b3f89ec48)

### Export
Once you can only see Kingdom titles when no titles are expanded (and there is a kingdom title with the same ID as each of the kingdoms that will be in the game when you run), and not a single Duchy or Kingdom complains that it has no owner set, just click "Purge Empty" for good luck, then you can choose Export File and then again in the bottom left of the WIP window. This will create a titles.xml file next to the executable of the program, with the hierarchy you created, and should be ready to be used as a replacement for the file in Banner Kings' mod folder to get the title hierarchy you want.

## Visual Tuning with the Map Tab
Finally, getting to the meat and potatoes of the program, you can head over to the Map tab at any time after having imported all the files you need. You technically don't even need to look at the Titles tab to start it up, though you do need to use that in order to create Duchy and Kingdom titles, hence why I covered it first.

Personally, for simplicity I recommend you Automatically generate titles before getting started with the Map, though you don't need to make any manual adjustments in the Titles tab.

To get started with the visual editor, right click the button in the top left, and you should be presented with something like this:

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/bc7bdc0c-d998-4ff1-a81e-356384312117)

### Camera Contols
The only real controls here, are to pan the view and zoom in.
You can zoom via the scroll wheel on the mouse, and pan the view around by middle mouse clicking and moving the mouse around.

### Colouring the Map to understand the hierarchy

In the top right, you can choose what to colour the titles by. These should be mostly self-explanatory to anyone who played Crusader Kings, but in summary, colour by Lordship, Barony, County, Duchy, Kingdom and Empire (the last one is placeholder until Banner Kings implements Empire tier) will colour the map based on the highest title that is associate with the given tiles on the map that is of the same or lower level as the one set to colour by.
Optionally, by turning on the "Dim Inapplicable Tiers" switch, you can instead show as gray any tiles that do not apply to that colouring. For Empire, Kingdom, Duchy and County, diming in this manner will gray out any areas that are not associated with an Empire, Kingdom, Duchy or County respectively. For Barony this means Towns and their associated villages will be grayed out, while for Lordship this means Towns and Castles will be grayed out.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/30ecb80f-cfcb-4875-9351-d3319e9de16b)

***Additionally*** because it might be more convenient for some, you can quickly cycle through the colour filters by using the + and - keys on the numpad.

### Actually editing the title hierarchy
The map tab is designed specifically to allow you to assign or reassign a title to a new liege with only 2 clicks.
This editing is extremely straightforward on the Map tab, but it does require minimal setup in the Titles tab, as the titles you are assigning *to* need to be visually present.
If you Automatically generated titles there, you're good to go. If not, you'll need every Kingdom and Duchy you actually want to use to have at least one real vassal, real vassal meaning one or more County for each Duchy. (Since Kingdoms can only have Duchy vassals, if their Duchy vassal has a real County vassal, it the Kingdom indirectly also has a real vassal.)

Once that's done, follow these simple steps:
1) Navigate to the colour filter that is of the level of title that you want to assign a new liege title to.
2) Click anywhere within the coloured area of the title you want to assign a new liege to. Now the title will be highlighted for you with a white border, and the colour filter will automatically jump one tier higher to show you what titles you can assign it to. (You can cancel the process by simply clicking on the same title again within the white borders.)
3) Click on the coloured area of the title you want to assign the title to.

And you're done! The title is now reassigned!

### Easy demo

As a little demo to help you get started, try the following with a vanilla setup, using automatically generated titles:
Colour by Duchy, and look at the area of the Southern Empire (Onira, Lyaron, that area.)

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/d81f1671-f5c4-4684-a28a-8b77b833723a)

As you can see, the Automatic generation made each town in the area have its own duchy.
Let's fix that, by assigning the County of Poros to be within the Duchy of Lycaron.
1) Simply switch to Colouring by County either by pressing - on the NumPad or with the dropdown menu. (You'll notice with Auto-generated titles that at the start, Duchy and County view will be identical since each town gets its own duchy.)
2) Click on Poros.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/d8274b98-1163-4e62-9c77-15ca565bebc4)

3) Click on Lycaron.
It's subtle, but you'll be able to see that the gray line separing Lycaron and Poros became slightly thinner.
And, if you recolour the map by Duchy (presing + on the numpad or using the dropdown menu), you should be able to see that indeed the County of Poros is now part of Lycaron's duchy!

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/69cd131c-fc00-43ec-b7c4-7292a0e9852d)

By simply repeating this process to assign every barony to whatver county you want them to be a part of, as well as for each County your chosen Duchy then Kingdom, you can create whatever kind of title Hierarchy you want! Plus, by being able to visualize the titles like this, you can find and fix any bordergore, a term you're familiar with if you played Crusader Kings.
Such as, this mess in Battania.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/947353c3-f916-4418-8c2c-7f4f3ca301ba)

While you can't exactly fix it on a fundamental level in the game without a mod, the villages' placement will remain the same, you can make it so Aster Castle is under the County of Dunglanys with two clicks, and bam, already much nicer.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/6f543a0f-ce31-4750-99f0-30b12c50c184)


## Importing Mod Files
So, with the actual funcionality of the program explained, we're just left with the integral question of how to import mods to work with this.
Basically, you simply need to import any files that define new Clans, new Settlements or override vanilla clans and settlements. Optionally, you can also import relevant localizations so that things are more legible when you work in the program (The program will put an "ML!" sign next to things that are missing localizations.), but this isn't strictly neccessary for the program to function correctly.

I'm going to use Calradia Expanded as an example of how to import these files. What the files are called for the specific mod you want to import is going to be different mod to mod, so I mainly recommend mod creators themselves to use this program to make Banner Kings patches, as they'll know where they put things, but for CE, here's the process as an example:

I'm going to assume you can find the mod's folder within your Steam Workshop folder, or wherever you put them manually. If you can't find the Workshop, you can easily google how to navigate to it.
The files you need from Calradia Expanded are `ModuleData\ce_settlements.xml` and `ModuleData\ce_settlements.xslt` within the Calradia Expanded folder. (CE does not come with any Localizations without CEK.)

To import one of them, click "Import File" in the top right of the program and in the FULL PATH field give it the full path to the file. This includes the path to the ModuleData folder, and the filename itself, so you end up with something like this as an example: `E:\SteamLibrary\steamapps\common\Mount & Blade II Bannerlord 1.1.6\Modules\CalradiaExpanded\ModuleData\ce_settlements.xml`
You can easily copy both from Windows Explorer, but if you happen to have them open in Notepad++ for example, you can right click their tab in that program and choose "Copy to Clipboard > Copy Full File Path".
Once you pasted the FULL PATH into the field, right above it choose from the drop down menu the type of file you're importing.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/a7075c01-f5cd-4536-b120-29e8a1b20374)

For a file that contains Settlement data, choose Settlement. For Clans choose Clan, you get the idea.
To make sure everything's good, if you want you can press "Test File", and it will do a test-import, and print out for you a summary what the contents of the file are that will be imported if you hit Confirm.

![image](https://github.com/Spriteanon/bannerlord-banner-kings-tools/assets/122367587/fe96fa15-0476-4c69-b81f-cccb5722aeae)


If you're satisfied, simply click Confirm, and everything should be loaded in from the file.
Once all relevant files have been imported, you can get working by creating Titles in the Titles tab, and then editing them either there on in the Map tab as described above.


***Important note:*** Generally, when working with mods, for best results you want to import things in the same order as they would be loaded during gameplay.
This means first you should load in all vanilla files (unless you're playing with a very special overhaul mod that instructs you to disable the Sandbox module or something), then the mods in the same order as your load order. On top of that, leave Overrides last on a per-mod basis. I.e. Import first module's .xml files, then that same module's .xslt files, then move onto the next mod and repeat.
For example, if you wanted to work with Vanilla + CE + CEK, the recommended order of importing is:
1) Import Vanila files as described at the top of this page.
2) Import ce_settlements.xml from Calradia Expanded.
3) Import ce_settlements.xslt from Calradia Expanded.
4) Import clans.xml and any/all localization files from the Languages folder of Calradia Expanded Kingdoms (there is a settlements.xml but it only contains data for the Ruins feature of that mod, and Ruins are not part of the Titles system any more than bandit hideouts or the training field are).
5) Import clans.xslt from Calradia Expanded Kingdoms.


## Conclusion
With that, you should know everything you need to know to use this program!
Have fun, and if there are any issues, don't hesitate to post them in the Issues tab here on Github!

## TL;DR, or Summary of best practice
1) Import all files you need.
2) Right click Automatic Generation in the Titles Tab
3) Right click Generate Map in the Map
4) Edit away
5) Click "Purge Empty" in Titles tab
6) Export
7) Replace Banner Kings' titles.xml with the newly generated one
8) Enjoy

