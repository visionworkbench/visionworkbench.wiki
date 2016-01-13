# Which method to use?

When you need to implement a new image processing function using Vision Workbench there are a number of ways to go about it.  Unfortunately it is very difficult to tell what the best method is.  Here is a list of potential approaches you should consider:

## A new image view.
**How:** Derive a new image view from ImageViewBase.  For an example, see the CorrelationView class in Stereo/DisparityMap.h.  

**Pros:**
- Offers the most control over what is going on.
- Many examples of this method is StereoPipeline.
- May be the easiest to get to compile.

**Cons:**
- Requires you to rewrite a lot of boilerplate code from the ImageView class.
- Takes up many lines of code.
- Tends to discourage code re-use.
- Maybe is not as efficient as other methods??

