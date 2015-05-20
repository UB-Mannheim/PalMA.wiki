Frequently Asked Questions
--------------------------

# How secure is PalMA?

PalMA has been developed for use in an intranet, not for networks with direct
connection to the Internet.

The intended deployment scenario is within the campus network of a University
that grants access to users only after authentication by WiFi. Using log files,
timestamps and IP addresses, all illegitimate usage in such networks can be
traced to a single person or a single workstation.  These limitations
notwithstanding, we are striving for making PalMA as secure as possible.

For example, access to the database and uploaded files is denied
if the Apache web server has been configured to comply with the access control
restrictions defined in the `.htaccess`.
