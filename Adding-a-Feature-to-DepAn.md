# Adding a feature to DepAn

All DepAn code is implemented as Eclipse plug-ins.  In order to add a plug-in to the DepAn product release, the plug-in is bundled as an Eclipse feature.  Most Eclipse features bundle multiple plug-ins.  Eclipse feature bundles are the components that are combined to create the DepAn product.

In addition to their definition of the project, the plugins and features need to be added to the Maven build process.  The Maven build process requires adding dependencies for these features and their plugins in several projects.

The DepAn product is structured as a single Eclipse feature.  That feature (`depan-`_Target_`-feature`) bundles together all the code features that are destined for the product release.  Adding new code to the DepAn product primarily requires adding (or adding to) a feature that encapsulates the new code into the `depan-`_Target_`-feature` definition.  In addition to extending product aggregating feature, 

The following checklist of repairs should minimize integration issues for new Maven components:

In the `depan-`_Target_`-feature/feature.xml` file, add the new feature as an Included Feature.  The feature must also be added as a `<dependency>` in the POM for the `depan-`_Target_`-feature`.

In the `depan-`_Target_`-release/DepAn-`_<Target>_`.product` file, add the new feature as a dependency.  With the Project Configuration Editor (PCE), the Dependency tab shows these features.  If the `depan-`_Target_`-feature/feature.xml` is configured correctly, pressing the Add Required button should make the appropriate changes.  DepAn features should be listed first.  Unless there is a specific version requirement, any version restriction should be removed from the features listed in the `DepAn-`_Target_`.product` file. The feature must also be added as a `<dependency>` in the POM for the `depan-`_Target_`-feature`.

In the POM for `depan-`_Target_`-master`, add the projects for all plugins and for the feature.  These should be added to their relevant sections in alphabetical order.
