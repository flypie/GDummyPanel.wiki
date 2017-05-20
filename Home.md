Welcome to the GDummyPanel wiki!

See https://www.youtube.com/watch?v=eu8H8R85Zik &  https://youtu.be/54pwhY98ih4 for windows examples and https://youtu.be/-dbyGP2sY6U for Linux

Goes with https://github.com/flypie/flypie-pi-qemu

The ‎software development was start on 24 ‎April ‎2017, ‏‎23:46:58. Let that give you an idea of how mature it is.

Compiles and Runs on both Windows & Linux.

# Why

This really isn't intended to be end product. While it will allow people simulate the IO, initially on only the PI, I'd like to get the protocol code added to the base QEMU and any applicable simulations. The high purpose would be to allow people to mock up user interfaces with their own client so they can tests the ergonomics before building the needed hardware. This would involve an almost complete rewrite of the software for each application, in just about any language that has a sockets library. To this end I've tried not to use any C/C++ specifics in the protocol it simple a list of of 16 bit, little endian values.
