Contributing
============

We welcome pull requests; please take a moment to go through our code and style guide. Note that not all existing code follows these; however all new code should.

Style & Code Guide
------------------
- Follow [PEP8](http://legacy.python.org/dev/peps/pep-0008/) in all things;
- Use [NumPy docstrings](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt) for documentation;
- Start private attributes and methods with an underscore;
- Avoid public attributes on classes that contain application logic, use accessors/settors instead. Classes that are mostly containers may use public attributes.