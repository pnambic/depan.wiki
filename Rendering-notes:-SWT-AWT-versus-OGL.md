# Rendering notes: SWT/AWT versus OGL

AWT provides a handful of classes that are convenient for geometric computations.  These include the Point2D and Rectangle2D classes.  These classes are easily used for calculating the geometry of OGL components.  However, the AWT coordinate system does not match the OGL coordinate system.  This can lead the unwary into some awkward coding situations.

SWT and AWT follow the common windowing conventions that the upper-left hand corner is (0,0), the X-axis increases from left to right, and the Y-axis increases from top to bottom.  From the perspective of graphics hardware, this makes complete sense.  The least significant bit is typically in the upper-left hand corner, and the most significant bit is in the lower-right hand corner.

Note that these axis configurations are different from traditional mathematical graphs.  In particular, in mathematical graphs the Y-axis increases from bottom to top, not the other way around.  OGL’s coordinate system mimics the coordinates system from mathematics, so the Y-axis orientation is reversed.  This axis inversion can confuse mappings between the Windowing coordinates and OGL coordinates

One particular problem occurs with the AWT Rectangle objects.  The convenient data structures uses floating point values to define a rectangle as the (x,y) coordinates of one corner, plus the (width, height) dimensions of the rectangles region.  Given the AWT definitions, the (x,y) coordinates are the “upper-left corner”, with positive widths and heights indicating the rectangle’s area.  Note that in this definition, height is the direction of increasing Y-axis values which just happens to be down.

When AWT Rectangle objects are used in OGL space, we need to understand that the Y-axis values increase in the opposite direction.  Therefore, the (x,y) coordinates are associated with the “lower-left corner”, and height increases from bottom to top.  It is a generally a mistake to create Rectangles for OGL use where the (x, y) coordinate matches the Javadoc claims for the “upper-left corner”.

For DepAn, most diagram computations are made within the OGL coordinate system.  Translation to window coordinates are rare, and should be made with care.  The Y-axis values require extra care to compute correctly.

