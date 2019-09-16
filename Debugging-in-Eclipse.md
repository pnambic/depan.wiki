# Debugging in Eclipse

Launching DepAn with the Eclipse launcher can be a bit problematic.  There are probably some unresolved configuration problem with plugin dependencies, but some of the simple ways to start the debugger don't seem to work.

Fortunately, once a debuggable launch configuration is created, it tends to be stable and can be reused.

## Create a new debug launch configuration

Using the PCE creates the basic launch configuration.  However, due to some unresolved configuration problems, the newly synthesized launch configuration will not start DepAn correctly.

1. Using the Package Explorer, open the `depan-win64-release` project.
2. Open the `DepAn-Win64.product` definition file.
3. Use the `Launch an Eclipse application in debug mode`.

This launch will fail, with output to the console about missing plug-ins.  Not a big problem, and it get fixed in the next step.

## Create launchable DepAn launch configuration

In this step, the launch configuration from the PCE is revised to work for debugging purposes.

1. Open the launch configuration editor from the menu item `Debug > Debug configurations...`.
2. Select the `DepAn-Win64.product` launch configuration, and duplicate it to a new configuration (e.g. `DepAn-Win64.product [launchable]`.
3. Select the duplicated configuration.
4. On the Plug-ins tab, Click the _Add Required Plug-ins_ button.  This adds 10-20 plugins, upping the total to around 109.
5. Click the _Apply_ button to save all the changes.

From here, you should be able to debug DepAn successfully with the new launch configuration.

Duplicating the launch configuration (vs. changing the generated launch configuration) avoids problems with
the PCE re-writing your changes on future updates.  With this power comes the responsibility to update the debug launch configuration if the PCE launch does ever change (e.g. a new plugin).

## Alternatives and Troubleshooting

Ensure that the launch configuration is set with Program to Run as _Run a product:_ `com.google.devtools.depan.DepAn`.

**On the Plugins tab**

1. Set _Launch with_: `plug-ins selected below only`.
2. Uncheck the Target Platform checkbox.  The removes all potential target plugins from the launch configuration.
3. Click the `Add Required Plug-ins` button.  This repopulates the Target Platform section with the required plugins.

After these changes, the list of plugins should show approximately 99 plugins in the launch configuration.
