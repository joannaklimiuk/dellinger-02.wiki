Given the usage model of Dellinger, we are following a divergent branch/tag strategy from what the upstream uses since our development goals are different.  Since we are supporting multiple releases at the same time instead of just the latest from each major branch, every version we support has it's own branch.  Subsequent releases for each branch are tagged though you can of course just still use the branch since branches always move forward.

# Intel Branch Names
Intel branch names are very simple. They are simply the name of the upstream version tag appended with '-Intel'.  Having the MyLibrary example, the upstream tag for MyLibrary 1.10.0 is MyLibrary-1_10_0. The Intel branch name for the Dellinger release versions is 'MyLibrary-1_10_0-Intel'.
