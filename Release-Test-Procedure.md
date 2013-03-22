The purpose of this document is to identify a bare minimum of testing steps which should be performed on any release candidate, before it is released.  

These steps should be performed from scratch on every new release candidate, even if there have only been trivial changes from a previous release candidate.

From a fresh installation of Integra Live:

1. Test every menu command on the system menu
2. Arrange view: creating, removing tracks and blocks.  Creating, editing and removing Envelopes.
3. Creating, editing, removing scenes.  Setting their modes and keyboard shortcuts.  Using the Next scene/prev scene function.
4. Module Graph: creating and removing modules, creating and removing module connections, setting attributes using via module properties
5. Live View: editing module attributes in live view
6. Scripting.  Create and execute a script, make sure you can read & write module attributes
7. Routing.  Create, edit and delete a route a) between module attributes b) control something by midi 
8. File IO.  Save and open a project.  Export and reimport a track.  Export and reimport a block.  Export and reimport a module.  
9. Block Library.  Instantiate all blocks in the system block library.  Add a user block to the block library, instantiate it, then remove it.
10. Info view.  Make sure it generally works, edit an info.
11. By now you have probably tested most context menu commands, but for completeness, go through each view that has a context menu, and if there's any command you haven't tried yet, try it.  These are the views that currently have context menus: Arrange View, Scripting View, Block Library, Live View, Module Graph, Module Properties, Timeline.
