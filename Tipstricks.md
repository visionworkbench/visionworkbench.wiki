# TipsAndTricks

Feel free to add small nuggets of wisdom to this page.


***

### Getting past "::operator()(....) has not been implemented" problems.

Sometimes when trying to process data you will run into this error.  Generally that function was not implemented because it is not efficient to process that view type on an individual pixel basis, so the rasterize functions must be used directly.  One way to get around this (if the view is small enough to fit in memory) is to introduce a new ImageView object to store the output of the offending view, and then pass that ImageView object to the rest of the processing chain.
***

### Using SelectPlane() and SelectChannel() on the left hand side of the equals sign. 

`SelectPlane()` and `SelectChannel` can be used to isolate and operate on one channel or plane of an image.  This expression can even appear an the left side of the equals sign in an expression:

    ImageView< PixelRGBA<vw::uint8> > my_image;
    SelectChannel(my_image, 3) = 255;   // Set alpha channel to opaque across the entire image.

***

### How to cast one ImageView as another

One type of ImageView can be casted as another by using the = operator:

    ImageView< PixelRGB<double> > color_image;
    ImageView< PixelGray<double> > gray_image = color_image; //Automatically casts RGB to grayscale

There are also `pixel_cast()` and `channel_cast()` functions. (Anyone have more info?)

***

### How to hunt down otherwise indecipherable errors

Often times, bugs will cause your program to just crash, and doing a stack trace in GDB won't provide much useful information. Vision Workbench has some exception-throwing capabilities, so you will get more useful debugging information by adding a try-catch block to the main body of your test program:

    int main(int argc, char** argv)
    {
    	try
    	{
    		//your code here
     	}
	catch(vw::Exception &e)
	{
		std::cout<<e.what();
	}
	return 0;
    }

***

### Integer data types as channels

Because data types vary between platforms, it is safer to use Vision Workbench's built-in data types, like `vw::uint32` instead of `int`, or `vw::uint8` instead of `char`.

***
