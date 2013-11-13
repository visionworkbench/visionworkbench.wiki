
The ImageView class is the standard image object in the Vision Workbench.  An ImageView is called a view because it actually points to a block of bitmap data residing somewhere else in memory, and you can have multiple views of the same data with different properties.  However, it is usually best just to think of an ImageView object as being an image.

The `ImageView` class has one template parameter, the PixelType.  This specifies whether the image is 
monochrome or color, whether there is an alpha channel, and so on.  Many pixel types themselves have a template parameter specifying the underlying type used to store each channel.  Some common examples are:
* `ImageView<PixelRGB<double> >` - A full-color, 3-channel RGB image 
* `ImageView<PixelGray<double> >` - A greyscale, single-channel image 
* `ImageView<double>` - A plain grid of numbers 
The last example is used in cases where the numbers have no special meaning or units, as in the case of filter kernels.  In all other cases it is preferable to use a more meaningful pixel type.

Typing out the full name of an `ImageView` type over and over again can get tedious.  Therefore, we suggest you put a line like this one at the top of your program:

`typedef ImageView<PixelRGB<double> > Image;`

Of course, you should replace the pixel type in that line 
with whatever pixel type you are using.  Then you can refer 
to images using the simple abbreviation `Image`.

# The ImageView Public Interface in a Nutshell

**Constructing**

`ImageView<PixelT> image;`   
`ImageView<PixelT> image(cols,rows);`   
`ImageView<PixelT> image(cols,rows,planes);`  

**Setting Dimensions**

`image.set_size(cols,rows)`   
`image.set_size(cols,rows,planes)`  

**Getting Dimensions**

`image.cols()`  
`image.rows()`  
`image.planes()`  

**Accessing Pixels**

`image(col,row)`  
`image(col,row,plane)`  

**STL Iterator**

`ImageView<PixelT>::iterator`  
`image.begin()`  
`image.end()`  

**Pixel Iterator**

`ImageView<PixelT>::pixel_iterator`  
`image.origin()`  

# A First Example

Here's a simple and complete example that reads in an RGB image 
from a file and prints out the value of the top-left pixel.
(This example also uses the FileIO routine `ReadFile()`.  Hopefully 
that is relatively self-explanatory.)

    #include <iostream>
    #include <vw/ImageView.h>
    #include <vw/FileIO.h>

    using namespace std;
    using namespace vw;

    typedef ImageView<PixelRGB<double> > Image;

    int main() {
      Image image;
      ReadFile( image, "test.jpg" );
      cout << "The upper-left pixel is " << image(0,0) << endl;
      return 0;
    }

That's all there is to it!

Note that most of our examples will not 
be complete programs like this one is, as that would involve too 
much repeated boilerplate code.  We will generally assume that you 
have included the proper header files, provided the appropriate 
`using` declarations, and defined an `Image` type to suit your 
needs.

### Pixel Iterators and STL Iterators

TODO

### A Second Example

TODO

### Shallow vs. Deep Copying

TODO

### Simplified Class Declaration 

For the detail-oriented.  The emphasis here is on the word simplified.


    template <class PixelT>
    class ImageView {
    public:
      typedef PixelT pixel_type;

      // Constructors
      ImageView();
      ImageView(unsigned cols, unsigned rows, unsigned planes=1);

      // Setting dimensions
      void set_size(unsigned cols, unsigned rows, unsigned planes=1);

      // Getting dimensions
      unsigned cols() const;
      unsigned rows() const;
      unsigned planes() const;

      // Accessing pixels
      pixel_type& operator()(unsigned cols, unsigned rows) const;
      pixel_type& operator()(unsigned cols, unsigned rows, unsigned planes) const;

      // STL iterators
      typedef /*...*/ iterator;
      iterator begin() const;
      iterator end() const;

      // Pixel iterators
      typedef /*...*/ pixel_iterator;
      pixel_iterator origin() const;
    };
