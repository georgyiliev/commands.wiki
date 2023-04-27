# SLN
## sln - create symbolic links

SYNOPSIS         [top](https://man7.org/linux/man-pages/man8/sln.8.html#top_of_page)

       sln source dest
       sln filelist

DESCRIPTION         [top](https://man7.org/linux/man-pages/man8/sln.8.html#top_of_page)

       The sln program creates symbolic links.  Unlike the [ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html)
       program, it is statically linked.  This means that if for some
       reason the dynamic linker is not working, sln can be used to make
       symbolic links to dynamic libraries.

       The command line has two forms.  In the first form, it creates
       dest as a new symbolic link to source.

       In the second form, filelist is a list of space-separated
       pathname pairs, and the effect is as if sln was executed once for
       each line of the file, with the two pathnames as the arguments.

       The sln program supports no command-line options.

SEE ALSO         [top](https://man7.org/linux/man-pages/man8/sln.8.html#top_of_page)

       [ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html), [ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html), [ldconfig(8)](https://man7.org/linux/man-pages/man8/ldconfig.8.html)

COLOPHON         [top](https://man7.org/linux/man-pages/man8/sln.8.html#top_of_page)

       This page is part of release 5.13 of the Linux man-pages project.
       A description of the project, information about reporting bugs,
       and the latest version of this page, can be found at
       https://www.kernel.org/doc/man-pages/.