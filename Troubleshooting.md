Here is a place to register some troubleshooting with the development or with the compilation.

# Autoconf

When run the `autogen.sh` script or run command like `autoconf` or `autoreconf -i`:

- if have error with output containing these lines: `syntax error near unexpected token '0.35.0'` and `IT_PROG_INTLTOOL(0.35.0)`,
  try to install *intltool* package.
  On debian like system: `sudo apt-get install intltool`

- if have a problem with a package dependencies, just install the needed package (particulary the development version).

- Application indicator can be enabled with `./configure --enable-appindicator=yes`