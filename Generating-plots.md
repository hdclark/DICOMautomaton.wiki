
In this tutorial, we'll inspect '4D' images and generate plots.


### Loading image files

First, load your '4D' images. Note that the 'time' axis can be anything numerical.
For example, 4DCT where the time axis is phase, or perfusion images where the time
axis is epoch, or MR diffusion images where the time axis is b-value.


### Isolate images

The plotting method is *greedy* in that it will attempt to extract a datum from
any available image. If your data set contains irrelevant images (e.g., pilot
scans, multiple scans using the sme protocol/sequence), you should either move
all '4D' images to a single array or delete the irrelevant files.

If your files are sorted by series, then the easiest approach is to only load
the relevant series one at a time.

Often, however, DICOM files are jumbled together, so you'll need to filter them.
Here is an example of a script that (1) partitions images into arrays where all
images in an array share the same 'SequenceName' metadata key-value, and (2)
deletes all the irrelevant images. We'll continue assuming your data is
organized this way.


![Partitioning](images/tutorial02/partitioning_images.png)


### Open time profiles

DICOMautomaton supports realtime plotting by dragging a mouse over the image. In
this case, we'll use the time profiles method. Start by enabling the viewer.

![Enable viewer](images/tutorial02/enable_viewer.png)

A 'Time Profile' dialog box should appear. Enable 'All arrays' and type the
metadata key of interest (in this case it's 'DiffusionBValue'). Note that you
can identify a suitable metadata key using the image metadata viewer.

![Select metadata](images/tutorial02/select_metadata.png)


### Exploring

Move the mouse cursor over the image viewer. The realtime plot should update
whenever possible. If it never updates, confirm the metadata key is correctly
typed.

![](images/tutorial02/realtime_plotting.mp4)

[Animation](images/tutorial02/realtime_plotting.mp4)


### Saving plots

If you want to save a plot, left-button click mouse while hovering an image. You
should get a pop-up asking to name the plot.

![Enable viewer](images/tutorial02/save-_as.png)

The plot selection dialog box will open and you can select which plots to show.

![Plot selection](images/tutorial02/plot_selection.png)

Save multiple plots to view them all on the same plot.

![Multiple plots](images/tutorial02/multiple_plots.png)

 
### Exporting plots

Plots ("line samples") are first-class objects in DICOMautomaton -- not the
rendering, but the data. To export a saved plot to file, run the following script.

![Exporting plots](images/tutorial02/export_plots.png)

In this case each plot will be saved in a file starting with 'C:/Scratch/plot'
but named sequentially to avoid name collisions and overwriting existing files.

![Export notice](images/tutorial02/export_notice.png)
 
Line samples inherit metadata from the images they are extracted from. They also
contain 4 columns, though the second and fourth are often ignorable (they can
sometimes contain uncertainty estimates).
 
![File contents](images/tutorial02/exported_line_sample.png)

Note that these files can also be imported into DICOMautomaton, including
metadata.

### Conclusion

This concludes the plotting tutorial. Besides viewing and exporting plots, it's
also possible to process them in various ways. This functionality will be
covered in a later tutorial.

