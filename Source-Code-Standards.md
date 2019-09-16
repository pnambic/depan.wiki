# Source Code Standards  
_Coding Standards for the DepAn Project_

## Introduction

This page codifies the standards for source code layout in the DepAn project.

In general, DepAn follows the Google coding standards for Java. Unfortunately, that standards document is not published externally. This page repeats some of the basic issues, and identifies project specific standards.

## Details

**Layout: Line Length, Indentation, and Related Issues**

Lines should be limited to 80 characters unless that is infeasible (e.g. long import names).

New statement blocks should be indented two spaces more than their parent context.

Folded lines should be indented four spaces more than their parent context.

Keep semantic units together rather then filling each line.

Tabs should never occur in the source code. All intendation uses space; and literal tabs for output should use the \t escape sequence.

**Import Usage and Order**

The ordering of import statements should be:

* DepAn imports (e.g `com.google.devtools.depan`)
* imports from third parties (e.g. `com`, `junit`, `net`, `org`)
* `java` and `javax`

The imports should be:
* alphabetical within each grouping. Capital letters are considered to come before lower case letter (e.g., Z before a).
* separated by a blank line between each major grouping (google, com, junit, net, org, java, javax).

Currently, there is no standard for the use of `import static`. If you are adding static imports, please be gentle and show good style.

Do not add imports simply to satisfy `{@link}` references. Instead, use the fully-qualified class name if the only reference to the type is within an `{@link}` Javadoc tags.

Eclipse user can import the `Tools/DepAn.importorder` file install these conventions.

## Naming Conventions
### Method Names
Method names should follow the JavaBeans standard of an initial verb, followed by additional nouns and phrases that specify the behavior.  The following verbs should be used as method prefixes.

Prefix | Behavior
-------- | --------
build | Provide the value of the indicated property, typically by constructing a new object.
change | Change some portion of the indicated property, but do not fire an event.
edit | Change some portion of the inidicated property, firing an event if appropriate.
get | Provide the value of the indicated property.  New object construction should be minimized.
set | Change the indicated property, firing an event if appropriate.
update | Change the indicated property, but do not fire an event.
