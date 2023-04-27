# lpc
## lpc - line printer control program (deprecated)

SYNOPSIS         [top](https://man7.org/linux/man-pages/man8/lpc.8.html#top_of_page)

       lpc [ command [ parameter(s) ] ]

DESCRIPTION         [top](https://man7.org/linux/man-pages/man8/lpc.8.html#top_of_page)

       lpc provides limited control over printer and class queues
       provided by CUPS. It can also be used to query the state of
       queues.

       If no command is specified on the command-line, lpc displays a
       prompt and accepts commands from the standard input.

   COMMANDS
       The lpc program accepts a subset of commands accepted by the
       Berkeley lpc program of the same name:

       exit Exits the command interpreter.

       help [command]

       ? [command]
            Displays a short help message.

       quit Exits the command interpreter.

       status [queue]
            Displays the status of one or more printer or class queues.

NOTES         [top](https://man7.org/linux/man-pages/man8/lpc.8.html#top_of_page)

       This program is deprecated and will be removed in a future
       feature release of CUPS.

       Since lpc is geared towards the Berkeley printing system, it is
       impossible to use lpc to configure printer or class queues
       provided by CUPS.  To configure printer or class queues you must
       use the [lpadmin(8)](https://man7.org/linux/man-pages/man8/lpadmin.8.html) command or another CUPS-compatible client with
       that functionality.

SEE ALSO         [top](https://man7.org/linux/man-pages/man8/lpc.8.html#top_of_page)

       [cancel(1)](https://man7.org/linux/man-pages/man1/cancel.1.html), [cupsaccept(8)](https://man7.org/linux/man-pages/man8/cupsaccept.8.html), [cupsenable(8)](https://man7.org/linux/man-pages/man8/cupsenable.8.html), [lp(1)](https://man7.org/linux/man-pages/man1/lp.1.html), [lpadmin(8)](https://man7.org/linux/man-pages/man8/lpadmin.8.html),
       [lpr(1)](https://man7.org/linux/man-pages/man1/lpr.1.html), [lprm(1)](https://man7.org/linux/man-pages/man1/lprm.1.html), [lpstat(1)](https://man7.org/linux/man-pages/man1/lpstat.1.html), CUPS Online Help
       (http://localhost:631/help)

COPYRIGHT         [top](https://man7.org/linux/man-pages/man8/lpc.8.html#top_of_page)

       Copyright © 2007-2019 by Apple Inc.

COLOPHON         [top](https://man7.org/linux/man-pages/man8/lpc.8.html#top_of_page)

       This page is part of the CUPS (a standards-based, open source
       printing system) project.  Information about the project can be
       found at ⟨http://www.cups.org/⟩.  If you have a bug report for
       this manual page, see ⟨http://www.cups.org/⟩.  This page was
       obtained from the project's upstream Git repository
       ⟨https://github.com/apple/cups⟩ on 2022-12-17.  (At that time,
       the date of the most recent commit that was found in the
       repository was 2022-06-27.)  If you discover any rendering
       problems in this HTML version of the page, or you believe there
       is a better or more up-to-date source for the page, or you have
       corrections or improvements to the information in this COLOPHON
       (which is not part of the original manual page), send a mail to
       man-pages@man7.org