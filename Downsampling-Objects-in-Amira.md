Often the object files you create in Display are too big (ie. have too many vertices/faces) to conveniently use in further applications (ex. MAGeT-Brain). This is a brief description of how to use the software Amira (http://www.fei.com/software/amira-3d-for-life-sciences/) (which is unfortunately not open-source) to downsample an object file. 

1. First, convert your .obj file into the Amira format .iv (the 'open inventor' format):

> bicobj2iv in.obj > out.iv

2. Load the .iv file into Amira. You will see it appear in the top left of the screen, in the "Pool" panel. This panel will document your pathway, aka. the steps you have taken to manipulate the file. 

3. Click on the loaded data, then click IvToSurface (the red button on the top). This will set up the command to convert your .iv file to a surface that you can see (you should see the command appear in the Pool panel). Something to note with Amira, you give it a command (for example IvToSurface), but that command is not executed until you click Apply (the green button on the bottom of the screen). 

4. Click Apply. You should see something called "GeometrySurface" appear in your pathway box. 

5. Right-click on GeometrySurface and click SurfaceView

6. In the box on the bottom left of the screen, find the option that allows you to change the number of faces (you might have to explore within this box  bit- I don't remember exactly which tab this option is in). It should say somewhere how many faces the surface currently has. Depending on how much smaller you want your file to be, adjust the number of faces (I normally reduce to 10% of the original). Click "Simplify Now". Since you're currently looking at the old surface, you won't see the change immediately. On the original SurfaceView box in your pathway, deselect the little orange square. This means that you aren't viewing that surface anymore. You should have a new GeometrySurface from the output of the simplification. Right-click on this and click SurfaceView. You should now see the downsampled surface. 

7. In addition to downsampling, you probably want to smooth the surface a bit. To do this, right-click on the most recent GeometrySurface, go to Compute->SmoothSurface. Click Apply. You should get a new GeometrySurface, which you can render into SurfaceView as before (make sure you deselect the orange squares on all the old SurfaceViews, otherwise you'll just be viewing all the surfaces you've made on top of each other). So you've now applied one smooth iteration to the surface, which probably didn't make a huge difference. It's a fine balance between smoothing enough to make a nice-looking surface, and smoothing too much so that you just have an amorphous blob. You can apply further smooth iterations by clicking on the SmoothSurface executable that should have appeared in your Pool panel and clicking on Apply. Your surface should update in real time. I normally find ~6 smooth iterations does the trick. 

8. Now click on the downsampled, smoothed GeometrySurface. Save this data in the the .iv format. 

9. The latest versions of Amira (v8.0+) unfortunately have a different .iv format than the earlier version (v2.1), so you have to convert the .iv you just saved to the old .iv format. (I have to figure out how to do this....)

10. The reason we had to do that conversion is because the following command, which will convert your .iv file back into a .obj file, only accepts the old .iv format. 

> iv2bicobj in.iv out.obj

You should now have a downsampled and smoothed object! 