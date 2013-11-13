# Working With Shallow Image Views 

The Vision Workbench uses a reference counting memory management system for keeping track of blocks of memory that contain image data.   The `ImagView<...>` object itself is just a "smart pointer" to another object that exists behind the scenes.   When you write the following code:


    ImageView<PixelHSV<uint8> > A;
    ImageView<PixelHSV<uint8> > B = A;      // Shallow Copy of A.  B and A point to the same pixel data. 

you are not actually alloctaing a new block of memory and copying the pixel data.  Rather, the new `ImageView<>` object increases the reference count of this behind-the-scenes object that manages the actual memory for you.  The `B` image is a ''shallow'' copy of the image data: it points to the same image data as the original.  The reference count to the pixel memory will be incremented and decremented as `ImageView`s that point to it are created and destroyed.  The behind-the-scenes pixel data will only be destroyed once all of the `ImageView`s that point to it have been destroyed.  ''[Note: you can force an ImageView to release it's reference to the pixel data using the `reset()` method if you want to more closely manage when the reference counted pixel data is deallocated.]''

This reference counting scheme has two important implications:
 * If you change the pixels in `B`, those changes would show up in image `A` as well.  
 * Because copies of `ImageView<...>` are shallow, they are an inexpensive to create and destroy. 

Now, what if you actually did mean to create a complete copy of the image, pixel data and all?  This operation is referred to as a '''deep copy'''.  In the Vision Workbench, you must be explicit if you want this copy behavior:

    ImageView<PixelHSV<uint8> > A;
    ImageView<PixelHSV<uint8> > B = copy(A);      // Forces a deep copy of A into B 

## Operations that create shallow copies of views #

When performing operations on a view, you may end up with either a shallow or a deep copy of the pixels, depending on what operations you are performing.  The table below summarizes all of the image transformations that result in a shallow copy of the original image.  


	Fill(Crop(input_image, 20, 20, 100, 100 ), 0.0);   // Fill the pixels in the original image with 0.0

	ImageView< PixelRGB<double> > output_image = Crop(input_image, 20, 20, 100, 100 );
	Fill(output_image, 0.0);   // Create a new 100x100 image and fill it with 0.0

