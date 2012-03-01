Because Oz is a general purpose utility, it has a few configuration options that make it more useful to someone who doesn't just want the (sensible) defaults that Oz provides.

==== Configuration file ====
Oz supports a configuration file in the standard ini format.  By default Oz will look in /etc/oz/oz.cfg for the configuration, though this can be overridden on the oz-install, oz-customize, or oz-generate-icicle command lines.  The ini file that Oz expects to see looks like:

<pre>
[paths]
output_dir = /var/lib/libvirt/images
data_dir = /var/lib/oz

[libvirt]
uri = qemu:///system
type = kvm
</pre>