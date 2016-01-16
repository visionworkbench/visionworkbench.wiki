# Which method to use?

When you need to implement a new image processing function using Vision Workbench there are a number of ways to go about it.  Unfortunately it is very difficult to tell what the best method is.  Here is a list of potential approaches you should consider:

## A new image view.
**How:** Derive a new image view from ImageViewBase.  For an example, see the CorrelationView class in Stereo/DisparityMap.h.  The meat of the new function needs to either be in the operator() function or in one of the rasterize functions.

**Pros:**
- Offers the most control over what is going on.
- Many examples of this method in StereoPipeline.
- May be the easiest to get to compile.
- Works with the commonly used vw:block_write_image function

**Cons:**
- Requires you to rewrite a lot of boilerplate code from the ImageView class.
- If you don't implement the () function, the class cannot be used with for_each_pixel, the PerPixelView class, or vw::write_image().
- Takes up many lines of code.
- More difficult to re-use parts of the code.


## Use a PerPixelView class
**How:** Make a new functor that is used as the second template argument to one of the PerPixelView classes, then pass in the input image and the functor.  The functor's operator() function will be applied to each pixel of the input image.

**Pros:**
- Be re-using the PerPixelView classes much less new code is required.
- Might be able to re-use the functor.

**Cons:**
- Only works for per-pixel operations, so no spatial operations.


## Use the for_each_pixel function
**How:** Make a new functor that is used as the second argument to the for_each_pixel function in Image/ImageViewBase.h.  The functor's operator() function will be called on each pixel of the input image.

**Pros:**
- Easiest way to access each pixel of an image.

**Cons:**
- Only works for per-pixel operations, so no spatial operations.
- The image view is const, so this is only for modifying the functor object.  Not sure why the image needs to be const.

## Use a PerPixelAccessorView class
**How:** ????.

**Pros:**
- ????.

**Cons:**
- ????.

## Find an existing function
**How:** There is a ton of code in Vision Workbench, maybe what you want is already there somewhere?