# DepAn Build and Release with Maven

DepAn’s build and release model for Maven follow the conventions of a **flat master** project organization.  This means that all Maven projects are siblings of one another in the same product directory.

Several of the third party libraries need to be repackaged before the Eclipse framework can use them.  The preliminary build transforms these third party libraries and installs them into your local Maven repository (`~/.m2/repository`).  Once these libraries have been installed, this build step can be omitted if third party dependencies are unchanged.

```
$ cd depan-library-master
$ mvn -U clean install
```

The primary build runs from the depan-plugin-master directory

```
$ cd depan-luna-master/
$ mvn clean install
```
 
After successful builds, each `-platform/target/products` directory will contain the release bits for the defining project.

If you only want to build the release for a specific platform, you can `cd` into that release’s build project for your Maven build.

## Project naming conventions

Template | Usage
-------- | --------
_xxx_`-master` | Aggregates a number of modules for a standard build.
_xxx_`-parent` | Defines a shared set of build configurations for a set of modules.
`depan-`_xxx_`-library` | A collection of third party code that is being repacked for use in the Eclipse RCP/OSGi context.
`Depan`_Xxx_ | A bundle of production feature code for inclusion in the release.
`depan-`_Target_`-release` | Bundle DepAn and support packages as a release for the Target platform.
`depan-`_Feature_`-feature` | Eclipse/Tycho aggregation of bundles (`Depan`_Xxx_) and libraries (`-library`) into releasable features (`-feature`) objects.
