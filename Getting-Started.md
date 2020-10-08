# Getting Started as a User
Currently, importing the library is not supported through any normal channels since it is fairly new and fresh. However, importing the library is still straight-forward. If you have a project directory you are working in, you can download the code into this directory:  
```
$ cd project_dir/
$ git clone https://github.com/JohnsonClayton/alexandria.git
```
Once the download is complete, you can import alexandria into your project using:
```python
import alexandria

# or

from alexandria import {object names}
```

There will be some dependencies required in order to use the library, however. I still have to make a way for the user to automatically check for the dependencies, however it will have to be manual for now. The required libraries are:  
 - numpy (data manipulation)
 - pandas (data manipulation *if that's what you are using*)
 - sklearn (machine learning implementations
 - tabulate (output)
