# Content Browser

[[Images/Content-Browser.png]]

The `Content Browser` is the place you can see all content imported into the engine that will be processed and exported during build, and also allow editing of the asset settings (like name and DFS folder).

# Importing and Refreshing Assets

[[Images/Import-Refresh-Assets.png]]

To import content you can either use the `Import Assets` button at the top, or by drag & drop content into the engine window (anywhere).

You can also click the `Refresh Assets` button whenever you want to see changes made to the assets made to the engine (eg.: when you change a sprite).

# Filters

[[Images/Filter-Assets.png]]

You can filter assets using its name (by typing on the `Filter Assets` input) or by type, by usign the `Filters` dropdown. They will impact both views.

# Views

[[Images/Change-Views.png]]

You have two ways of viewing the assets, a list and a grid view. Both support the same functionality, the only difference is how you view them. You can switch between them by click the buttons on the top-right side of the Content Browser.

## List View

[[Images/List-View.png]]

Shows a list of all the assets on a tree view with each node branch being a different DFS folder. It will also display the type of asset as a badge on the left side of each asset.

## Grid View

[[Images/Grid-View.png]]

Shows a grid with all the assets as if you were seeing them on a file explorer. It shows a thumbnail of the asset (assets that do not have an image have an image that describes its type), the DFS folder, and its name.

This view will re-adjust according to the window size.

# Editing

[[Images/Editing-Asset.png]]

To edit any asset you can simply left-click on them and its settings will be displayed at the bottom of the Content Browser. You can check the details for each type of content on their respective wiki pages.

# Options

On each asset, by right-clicking, you can see the options you have for them:

- Edit Settings: allow you to open the settings window for that asset (same as if you left-click it)
- Copy DFS Path: will copy the path you will use when loading the asset in your game.
    - This option will change for maps, where it will give the option to copy the DFS path for each individual layer.
- Delete: will delete the asset. This action is not reversable, and will also delete the asset inside the assets folder.