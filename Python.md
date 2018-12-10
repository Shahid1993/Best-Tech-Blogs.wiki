* [How To Install the Anaconda Python Distribution on Ubuntu 16.04](https://www.rosehosting.com/blog/how-to-install-the-anaconda-python-distribution-on-ubuntu-16-04/)

* [what exactly the python's file.flush() is doing?](https://stackoverflow.com/questions/7127075/what-exactly-the-pythons-file-flush-is-doing)

	There's typically two levels of buffering involved:

	1. Internal buffers
	2. Operating system buffers  

	The internal buffers are buffers created by the runtime/library/language that you're programming against and is meant to speed things up by avoiding system calls for every write. Instead, when you write to a file object, you write into its buffer, and whenever the buffer fills up, the data is written to the actual file using system calls.

	However, due to the operating system buffers, this might not mean that the data is written to disk. It may just mean that the data is copied from the buffers maintained by your runtime into the buffers maintained by the operating system.

	If you write something, and it ends up in the buffer (only), and the power is cut to your machine, that data is not on disk when the machine turns off.

	So, in order to help with that you have the `flush` and `fsync` methods, on their respective objects.

	The first, `flush`, will simply write out any data that lingers in a program buffer to the actual file. Typically this means that the data will be copied from the program buffer to the operating system buffer.

	Specifically what this means is that if another process has that same file open for reading, it will be able to access the data you just flushed to the file. However, it does not necessarily mean it has been "permanently" stored on disk.

	To do that, you need to call the `os.fsync` method which ensures all operating system buffers are synchronized with the storage devices they're for, in other words, that method will copy data from the operating system buffers to the disk.

	Typically you don't need to bother with either method, but if you're in a scenario where paranoia about what actually ends up on disk is a good thing, you should make both calls as instructed.

* [Pipes in Python](https://www.python-course.eu/pipes.php)

* [The Python Exception Class Hierarchy](https://airbrake.io/blog/python-exception-handling/class-hierarchy)

* [Manually raising (throwing) an exception in Python](https://stackoverflow.com/questions/2052390/manually-raising-throwing-an-exception-in-python)  
	In Python3 there are 4 different syntaxes for rasing exceptions:

		1. raise exception 
		2. raise exception (args) 
		3. raise
		4. raise exception (args) from original_exception

* [socket — Low-level networking interface](https://docs.python.org/3.0/library/socket.html#module-socket)

* [How to send emails using Python](https://medium.freecodecamp.org/send-emails-using-code-4fcea9df63f)

* [queue](https://docs.python.org/3/library/queue.html) — A synchronized queue class

* [xml.sax](https://docs.python.org/3/library/xml.sax.html) — Support for SAX2 parsers

* [xml.dom](https://docs.python.org/3/library/xml.dom.html) — The Document Object Model API

* [Python - Regular Expressions](https://www.tutorialspoint.com/python/python_reg_expressions.htm)

* [Python - CGI Programming](https://www.tutorialspoint.com/python/python_cgi_programming.htm)

* [Python - MySQL Database Access](https://www.tutorialspoint.com/python/python_database_access.htm)

* [Python - GUI Programming (Tkinter)](https://www.tutorialspoint.com/python/python_gui_programming.htm)

* [Python - Extension Programming with C](https://www.tutorialspoint.com/python/python_further_extensions.htm)

* 