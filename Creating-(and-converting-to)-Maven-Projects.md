# Creating (and converting to) Maven Projects

The m2e Configure/Convert to Maven Project wizard is the best way to add the Maven nature and its builders to an Eclipse project.  However, it is not a simple one-click operations.  The Configure/Convert to Maven Project wizard does more then add the Maven nature and initialize the `pom.xml` file.  A handful of cleanup steps are necessary to match the normal DepAn build context and conventions.

If you are creating a new plugin or feature, use the Eclipse PDE tools to initially create the project.  After the RCP project has been created with the correct Java and PDE natures and builders, the project can be converted to an m2e Mavenized project.  Creating an empty Maven project first is the hard way to combine these behaviors. 

## Maven Conversion Cleanup

The following checklist of repairs should minimize integration issues for new Maven components:

* At least on Windows platforms, the `pom.xml` creation wizard seems to use the OS-based line separators, not the the workspace’s line separators.  Use the File > Convert Line Delimiters To... > Unix menu item to ensure consistency with other DepAn files.  Also ensure that the last line is terminated with a line separator.

* The `pom.xml` creation wizard does not provide an option to specify the parent project.  This must be added manually.

* Once the parent project is added, the POM’s `groupId` will be a duplicate of the parent’s `groupId`.  The project’s `groupId` element should be deleted.

* The `pom.xml` creation wizard only knows a few packaging types.  Depending on the component, add the correct Tycho packaging type to the POM.  This is most likely one of the following: `<packaging>eclipse-plugin</packaging>` or `<packaging>eclipse-feature</packaging>`. If the new component is a third-party library or a releasable product, other POM packaging types and configuration options are needed.

The Configure/Convert to Maven Project forces the project to use Java 1.5.  This results in strange entries in the `.classpath` and the `.settings/org.eclipse.jdt.core.prefs` files.  To restore the Workspace Java (Java 1.7 [Oct-15]), two steps are required:

* In the Project’s property editor on the Java Compiler page, uncheck the “Enable project specific settings” box.  This undoes the JDT preference changes.  Delete the `.settings/org.eclipse.jdt.core.prefs` file, since Workspace preferences will be used.

* In the Project’s property editor on the Java Build Path page, display the Libraries tab and select the JRE System Library.  Pressing he Edit... button brings up a JRE System Library dialog.  Select the Workspace default JRE to remove the J2SE-1.5 libraries from the `.classpath`.

## Other cleanups

* It’s nice to remove the injected attributes elements from the `.classpath` file.  The `pomderived` and other attributes are mostly noise.  Be careful to properly terminate the self-contained `classpath` tag (with “/>”) after removing the nested attribute elements and the closing `</classpath>` tags.

* Non-code projects (e.g. features) do not need a source tree.  The `src` tree should be deleted, and the `.classpath` entries for `src/main/java` and `src/test/java` should be deleted.  There project should retain their Java and PDE natures and builders.

* Check whether any newly created files have their executable bit set.  Use `chmod a-x` to remove this from most files.

* If you’re converting an existing Eclipse project, delete the `bin/` directory of compiled artifacts.
