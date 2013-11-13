# Building Doxygen Documention

You can build a local copy of doxygen documentation in your currently checked out source tree.  To do so, you simply run `make doxygen` from the top level of the source tree.  This will generate documentation in the `docs/html/` folder.  You can get to the start page for the documentation by loading the 'index.html` file in this directory.

There is also a relatively up-to-date copy of the documentation served at [http://pepe.arc.nasa.gov/irg/vw/doxygen/ pepe.arc.nasa.gov] (you must be behind the Ames firewall to connect to this link).  This copy of the documentation has the advantage that search functionality is enabled and working.


# Customizing the Doxygen Documentation

The doxygen settings file for the Vision Workbench resides at `src/vw/Doxyfile`.  You may edit this file to customize the documentation, but *beware*, this file is version controlled, so your changes will propogate to other user's copies of the source tree as well.  If you make a change to this file, be sure to email the Vision Workbench [mailto:vwb@nx.arc.nasa.gov mailing list]