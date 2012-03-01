==== NAME ====
oz-generate-icicle - tool to generate an ICICLE (package manifest) of a disk image

==== SYNOPSIS ====
oz-generate-icicle [OPTIONS] &lt;tdl-file&gt; &lt;libvirt-xml-file&gt;

==== DESCRIPTION ====
This is a tool to generate a package manifest (also called ICICLE) from a disk image. This program can be used as a counterpart to oz-install, though it does not have to be used in conjunction.

Note that oz-generate-icicle does the actual work using a combination of KVM and libvirt, so both of these must be available (and working) for oz-generate-icicle to have a chance to succeed.

==== OPTIONS ====
'''-c &lt;config&gt;'''
Get the configuration from config file '''config''', instead of the default /etc/oz/oz.cfg. If neither one exists, Oz will use sensible defaults. The config file is in standard ini format; for an explanation of the sections and keys, see the '''CONFIGURATION FILE''' section.

'''-d &lt;loglevel&gt;'''
The log levels are:
* 0 - errors only (this is the default)
* 1 - errors and warnings
* 2 - errors, warnings, and information
* 3 - all messages
* 4 - all messages, prepended with the level and classname

'''-h'''
Print a short help message

'''-i &lt;icicle&gt;'''
oz-generate-icicle will normally write the ICICLE XML to stdout. To have oz-generate-icicle write the ICICLE to a file instead, use the -i option.

