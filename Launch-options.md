When launching the GUI, you can specify options on the command line.

## Basic options

Name                | Description
---                 | ---
--help              | Print a list of available arguments
--jar \<path\>      | Jar file to open at startup
--mappings \<path\> | Mappings directory to open at startup
--profile  \<path\> | Profile json to apply at startup
--single-class-tree | Unify the deobfuscated and obfuscated class panels

## Editing options
By default, everything is editable.

Name                 | Alias | Description
---                  | ---   | ---
--edit-all           | -e    | Enable editing everything
--no-edit-all        | -E    | Disable editing everything
--edit-classes       | -c    | Enable editing class names
--no-edit-classes    | -C    | Disable editing class names
--edit-methods       | -m    | Enable editing method names
--no-edit-methods    | -M    | Disable editing method names
--edit-fields        | -f    | Enable editing field names
--no-edit-fields     | -F    | Disable editing field names
--edit-parameters    | -p    | Enable editing parameter names
--no-edit-parameters | -P    | Disable editing parameter names
--edit-locals        |       | Enable editing local variable names
--no-edit-locals     |       | Disable editing local variable names
--edit-javadocs      | -d    | Enable editing Javadocs
--no-edit-javadocs   | -D    | Disable editing Javadocs
