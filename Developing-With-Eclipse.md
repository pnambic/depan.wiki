# Developing with Eclipse

If you are developing on Windows, ensure that Eclipse is configured to follow the DepAn coding convention.  See [Configuring Eclipse on Windows](https://github.com/google/depan/wiki/Configuring-Eclipse-on-Windows-for-DepAn-Development) for more details.

## Development Environment

DepAn development assumes a Unix-like environment.  This primarily means a `bash` shell, with Java 7 and Maven available on the path.  Windows-based developers will probably need to install Cygwin.  See [Configuring Eclipse on Windows](https://github.com/google/depan/wiki/Configuring-Eclipse-on-Windows-for-DepAn-Development) for more details.

## Clone Repository

The [DepAn git repository](https://github.com/google/depan) is hosted here, on GitHub.

```
git clone git@github.com:google/depan.git
```

## Command Line Build

Use the `Tools/buildRelease.sh` script to complete an initial Maven build before starting Eclipse. This creates several library files that are necessary for DepAn integration with the Eclipse IDE.

## Configure Workspace

Start Eclipse with a new workspace, and configure it with the following projects and settings.

1. Ensure UTF-8 character encoding and Unix line-endings (“\n”). These settings are within Preferences > Workspace.
2. Import only the three projects `depan-luna-target`, `depan-osgi-library`, and `Tools` .
3. Open DepAn RCP Target (depan-luna-target.target) with Target Editor.
4. Press the Resolve Target Definitions button.  Wait a minute or so for Eclipse to finish its resolution.
5. Set the imported and resolved DepAn RCP Target as the workspace's Target Platform.<p>This selection can be verified under Preferences > Plug-in Development > Target Platform.</p>
6. Under Preferences > Java > Code Style > Code Templates, press Import... and load the `DepAn_codetemplates.xml` file from `Tools/` for source code conventions.
7. Under Preferences > Java > Code Style > Formatter, press Import... and load the `DepAn_codestyle.xml` file from `Tools/` for source code conventions.
8. Under Preferences > Java > Code Style > Organize Imports, press Import... and load the `Depan.importorder` file from `Tools/` for import order management.
9. Import all projects from depan repository.
  * Except Test projects.  If you import them accidentally, they can just be deleted from the workspace.

## First Build

Once all the projects have been imported, a full build or a Maven update may be necessary.

For the first build on an Eclipse installation, the m2e plugin will report errors about unrecognized packaging types (`eclipse-plugin`, etc.).  If this happens, use the Quick Fix option to install the Tycho m2e connector.