In this tutorial, we'll open a 3D CT scan for viewing.

### Getting `DICOMautomaton`

First, download a recent build of DICOMautomaton. 
See <https://gitlab.com/hdeanclark/DICOMautomaton/builds/artifacts/master/download?job=cross_compile_mxe> for Windows (`usr/bin/dicomautomaton_dispatcher.exe') and <http://halclark.ca/ci/DICOMautomaton-latest-x86_64.AppImage> for Linux (sorry -- Mac not currently supported).

### Loading image files

Run the program without any command-line arguments.
The `SDL_Viewer` interactive workspace will appear. Select `File > Open` menu option to open the file selector.

![](../images/tutorial01/file_open.png)

Normally DICOM image files (CT, MR, PET, ...) would be selected, but we'll use FITS-format files here. Each image is a
2D 'slice' through the 3D volume.

![](../images/tutorial01/file_selection.png)

### Reordering images

Files lacking appropriate metadata (such as FITS files) might be loaded in the wrong order, so we’ll re-order them
according to the position in 3D space.

![](../images/tutorial01/reorder_images_custom.png)

Edit the script (note the trailing ‘,’ on the “ImageSelection …” line) and click the `Run` button. (Congratulations! You
just ran your first `DICOMautomaton` script!)

![](../images/tutorial01/reorder_images_custom_2.png)

### Navigating images

To navigate through the 3D volume, click on the `Image Navigation` sliders. Scrolling the mouse wheel, using the
middle-mouse button, and `ctrl`-clicking on the image will also help you navigate.

![](../images/tutorial01/image_navigation.png)

Hovering the mouse over the image will cause a tooltip to appear. It contains information about the specific voxel that
the mouse is hovering over.

![](../images/tutorial01/mouse_hover.png)

### Adjusting the image

The window and level settings and colour map can be altered in the `Adjust` menu.

![](../images/tutorial01/menu_adjust.png)

There are several preset window and level settings, or you can adjust them directly.

![](../images/tutorial01/window_and_level.png)

There are also several colour maps to choose from.

![](../images/tutorial01/colour_map.png)

### Conclusion

This concludes the first tutorial!

![](../images/tutorial01/final_view.png)

