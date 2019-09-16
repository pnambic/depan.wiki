# Creating a new Analysis model

## Overview

At it's heart, DepAn relies on a generalized notion of dependency graphs.  It understands about different types of nodes and different types of edges.  All dependencies are represented by directed edges between nodes and each edge represents a particular kind of relation.  The different types of nodes and relations define a dependency analysis model.

Extending DepAn with a new dependency analysis model is a fairly simple process.  Some node and relation types, such those provided by the `FileSystemPlugin`, can be reused in many different analysis models.  However, most analysis models need to add at least a few new node and relation types.  The node and relations types themselves are pretty simple to define.  Often, the main effort is providing the Eclipse integration and rendering tools for the new types.  By following the structure below, this work can be accomplished with a minimum of effort.

Often, an analysis model should be split into two (or more) components:  a defining plugin that provides the node and relation types necessary for representing the required dependency graphs.  The second (and additional) plugins provide "wizards" that can build such dependency graphs from different sources.  Often, it is good to have a separate wizard builder plugin for each kind of dependency source.

## Dependency Definition Plugin Structure

A dependency definition plugin provides the node and relation types used to represent a set of dependencies.  Additionally, this plugin needs to provide rendering and integration services for the Eclipse/DepAn user interface.

In the following description, _analysis_ and _Analysis_ in italic font, indicate the name of your new analysis model.  Words in `monospace` font indicate a recommend suffix or prefix for the indicated class or package.  As is conventional with Java development, all of these sub-packages would be a child of some larger organization (e.g. `com.google.devtools.depan`).  Currently, `com.google.devtools.depan.javascript` provides the best example of this structure.

The basic components are:

_analysis_
* _Analysis_`Plugin.java`:  Implements the SourcePlugin interface.
* _Analysis_`Resources.java`:  Defines the plugin's id, and provide access to sharable resources.

_analysis_`.eclipse`
* `IconTransformer.java`: Provide the icon for each element type.
* `ImageTransformer.java`: Provide a larger image for each element type.
* `NodeComparator.java`: Define the categories for each Kind in this analysis, and their sorting order.
* `NodePainter.java`: Provide a Kind-based color for each element type.
* `ShapeTransformer.java`: Define the shape for each element type.

In general, analysis types should be separated from the analysis process.  Sometimes however, such as with the FileSystemPlugin, there is a natural association of a builder with the analysis types.  When such a situation is useful, these class and file names should be used.

* `New`_Analysis_`Page.java`: Layout the Wizard page for a new analysis.
* `New`_Analysis_`Wizard.java`: Manage the process of building a new analysis.

_analysis_`.editors`
* `ElementEditors.java`: Provide restructuring editors for each analysis Kind.

_analysis.graph_
* _Analysis_`Element.java`: Define the base Element class for this analysis.
* _Analysis_`ElementVisitor.java`: Define an Visitor for each Kind in this analysis.
* _Analysis_`Relation.java`: Define all the Relations added by this analysis.
* _AnalysisKind_`Element.java`:  One for each Kind in this analysis.

_analysis_`.integration`
* _Analysis_`Definitions.java`: Bundle Kinds and Relations for integration, and configure an XStream for serialization.
* _Analysis_`ElementDispatcher.java`: Extended Visitor pattern, with match() stubs for each Kind in this analysis.
* _Analysis_`RelationSets.java`: Semantically meaningful subsets of Relations in this analysis.

In addition to implementing the source analysis process for your dependency builder, you will need to export an extension for `com.google.devtools.depan.eclipse.sourceplugin`.  This should be configured in the `MANIFEST.MF` for your dependency definition plugin.

## Dependency Generation Plugin Structure 

In the following descriptions, _source_ and _Source_ in italic font, indicate the name of your source analyzing plugin.  Other conventions are similar as for the Dependency Definition structure.

The basic components are:

_source_`.eclipse`
* `New`_Analysis_`Page.java`: Layout the Wizard page (form) for a new analysis.
* `New`_Analysis_`Wizard.java`: Manage the process of building a new analysis.

Additional classes and packages beneath the source package should be added as necessary to handle more complex dependency generation tasks.

In addition to implementing the source analysis process for your dependency builder, you will need to export an extension for `org.eclipse.ui.newWizards`.  This should be configured in the `MANIFEST.MF` for your dependency generation plugin.
