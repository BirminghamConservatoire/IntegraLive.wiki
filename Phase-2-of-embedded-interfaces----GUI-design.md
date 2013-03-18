The purpose of this document is to identify what already know, and what we still need to decide, relating to the GUI for embedded interfaces functionality.

# How should module library handle multiple modules of same origin?

* Convert module library to an Accordion Control.  Accordion headings the are 'default' modules when multiple versions are available, and accordian content is an indented sub-list of all available versions.  A sub-region of each accordian header should be used to open the accordion group, so that it's possible to drag a header directly without opening.

* Accordion content to be sorted by type ( system then 3rd party then embedded ), with modification timestamp as secondary sort key
	
* Treat first module in sorted list as 'default' module

* Incorporate module type into module name, in popup menu EG [flanger (system), flanger (3rd party)].  Use variable height item rendered to ensure enough space.

* Employ different coloured tints to distinguish between system, 3rd party or embedded

* Use info view to display module type, author and creation date for accordion content

* Eventually we should add keyboard navigation + enter for instantiation, and double-click for instantiation.

* Initially the existing item renderer will be used, Jamie to create mockup for new visual appearance of Module Library item renderer.  Same new renderer would then be used for block library.

# Other tasks users will need to be able to do:

## Upgrading modules from older to newer versions 
(or, potentially, downgrading from newer to older versions, or sidegrading between divergent versions of a similar age!)

Do we want to allow per-module or per-container upgrading?  Or would we only allow the upgrading of all modules of a certain type?
			
The former is more powerful, but the gui for it would have to be more complicated.

## Installing and uninstalling 3rd party modules / bundles of 3rd party modules.  
		
Maybe we could make module creator export native installers for windows / osx packages.  

Another option would be to put the functionality to install/uninstall into IntegraLive itself

There's an issue with uninstall vs undo.  What happens if the user creates an instance of a 3rd party module, deletes the instance, uninstalls the module, and then presses 'undo'?
		
One solution: force the user close the app or revert to empty new project when installing/uninstalling 3rd party modules.  

Another solution: include install/uninstall operations in the undo stack, so if you uninstall a module, and then hit 'undo' it is reinstalled
	
We need to decide whether these new bits of functionality should be added to the module library, or accomplished via a new 'module manager' view.  And in either case, we need to settle on the specifics of how they will work
	
## Other functionality

* Tags in module library.  Multiselect list of 20 or so most popular tags at top of list, filter modules by selected tags
