# Using `FreeTransform()` and `FixedTransform()` to transform images 

Image transformation, or warping, is a common image processing operation that typically involves the following two steps:

 1. Given the coordinates `Xout` of a pixel in the output image, apply a transformation that yields the coordinates `Xin` of a source pixel in the input image.
 2. Use some interpolation scheme to determine the pixel value of the input image at `Xin` and set the value of the output image at `Xout` to this value.

When formulating a new image transformation algorithm, the developer is generally interested only in changing the transformation in step 1.  The generic code for interpolation and logic for copying pixels from the source image to the destination image remains the same.  The VisionWorkbench packages up this generic code and provides it through one of two simple interfaces:


    template <class PixelT, class FunctorT, class InterpolationT>
    FreeTransform(ImageView<PixelT> image, FunctorT functor, InterpolationT interpolation_type )

    template <class PixelT, class FunctorT, class InterpolationT>
    FixedTransform(ImageView<PixelT> image, FunctorT functor, InterpolationT interpolation_type )


(See the doxygen documentation for Transform.h for more details on various versions of these functions.)

# Basic Image Transformation: `FixedTransform()`

`FixedTransform()` will transform the image as described in steps 1 and 2 above.  The user can optionally specify the size of the output image, but the default is for the output image to be the same size as the input image.  To specify the transformation, the user simply has to supply a function or function object in the following format:

    class ExampleFunctor {

     public:  
      ExampleFunctor() {}
  
      template <class PointT>
      inline Point2D<double> operator()(const Point2D<PointT> &p) const {
        return Point2D<double>(p.x + 10, p.y + 10);   // Shift the image by 10 pixels in x and y
      }
    };

The important thing is that this functor defines an `operator()` that takes a Point2D<PointT> argument and return a Point2D<double> argument.  It is important to remember that this transformation specifies the transformation from pixel coordinates in the ''output'' image to pixel coordinates in the ''input'' image.  To use this functor, the user would simply invoke one of:

    transformed_image = FixedTransform(image, ExampleFunctor(), vw::interpolation::nearest_pixel() );   
    transformed_image = FixedTransform(image, ExampleFunctor());        // Defaults to bilinear interpolation

Notice the final argument in the first line above: it has a set of parentheses because nearest_pixel is itself a function object that tells the VisionWorkbench transform routines what kind of interpolation to use.  Currently, there are three options:


    vw::interpolation::nearest_pixel()
    vw::interpolation::bilinear()
    vw::interpolation::bicubic()

# Automatic Resizing: `FreeTransform()`

In general, transformations are computed with the origin (0,0) at the upper left corner of the image.  For some transformations, such as a simple rotation, this can be inconvient because there is no way to resize the image to fit the entire transformed output image into the lower right quadrant (+x,+y) of the image space.  In this case, you must shift the origin of the image.  The VisionWorkbench `FreeTransform()` routine does this automatically: it computes the bounding box of the output image (if it can), and shifts and scales the output image to contain the ``entire`` transformed image. 

However, in order to enable this functionality, you must specify an additional member in your transformation functor called `forward()`.  The `forward()` routine is the exact inverse of the `operator()`: it takes a pixel in the ''input'' image and produces a pixel in the ''output'' image.  This enables FreeTransform() to quickly rasterize over the pixel coordinates of the input image, apply the `forward()` transformation to each coordinate, and build up a bounding box for the output image.  This bounding box is used to determine the output size and shift of the output image.  Warning: your code will not compile if you supply FreeTransform() with a functor that does not implement `forward()`.  Here is a compliant example functor that can be used to rescale an image with an arbitrary scale factor:

    class FreeTransformExampleFunctor {
      double m_scale_factor;

     public:  
      FreeTransformExampleFunctor(double scale_factor) : m_scale_factor(scale_factor) {}
  
      template <class PointT>
      inline Point2D<double> operator()(const Point2D<PointT> &p) const {
        return p * m_scale_factor;  // Scale the image
      }

      template <class PointT>
      inline Point2D<double> forward(const Point2D<PointT> &p) const {
        return p / m_scale_factor;
      }
    };

# Radial Transformation Functors 

With all of the gory details of transforming images abstracted away, it is now very simple to define entire classes of transformations by creating transformation functors.  For example, the VisionWorkbench provides a transformation functor called `RadialDistortionTransformAdaptor` that converts from euclidean coordinates in pixel space to a cylindrical coordinate system in which the center of the image is the origin and the middle of the right edge of the image is '[r = 1.0, theta = 0.0]'.  (The middle of the left edge of the image is thus at '[r = 1.0, theta = pi]').  You can use this functor to "adapt" a radial distortion functor that computes a transformation in cylindrical coordinates to the euclidean coordinate system that FixedTransform() and FreeTransform() use.  For example, you could write a simple radial distortion functor that rotates an image around the image center:

    class SimpleRadialFunctor {
     double _theta;
     public:
      SimpleRadialFunctor(theta) : _theta(theta) {}
  
      template <class PointT>
        inline Point2D<double> operator()(const Point2D<PointT> &p) const {
        return Point2D<double>(p.x, p.y+_theta);  // Rotation
      }
    };

You can use the radial adaptor and `SimpleRadialFunctor' using one of the two methods:

    new_image = FixedTransform(image, RadialTransformAdaptor(SimpleRadialFunctor(M_PI/3)));
    new_image = FixedRadialTransform(image, SimpleRadialFunctor(M_PI/3);                                //   Syntactic sugar

The second line above is simple an short inline function that calls `FixedTransform()` using a `RadialTransformAdaptor()`.  It may make your code more readable to use this convenience function.  

# Other Convenience Methods

We provide several convenience methods in Transform.h for performing common transformations.  Consult the doxygen documentation for a current list.  However, to summarize, we provide:

 * '''Homography''': Transform an image using a Homography (3x3 homogeneous matrix).  

    `H = some 3x3 vnl_matrix<double>...`
    `new_image = FreeTransform(image, H);`    

 * '''Resample''': Resample the image (with interpolation).  Note that you probably will want to apply some sort of blurring or averaging filter before you downsample, otherwise you may observe aliasing artifacts in the output image.

    `new_image = Resample(image, 0.5);   // Resample by a factor of 1/2`


 * '''FreeRotate''': Rotate the image an arbitrary amount, and resize the output image to contain the entire rotated image.  

    `new_image = FreeRotate(image, M_PI/3);`


----
Michael Broxton
