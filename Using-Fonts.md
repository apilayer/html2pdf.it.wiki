HTML2PDF.it relies on the fonts available to the operating system of the **server** it is installed on.

On most Linux installations, de-facto standard fonts like _Arial_ or _Times New Roman_ are not installed and might not be displayed correctly in the generated pdf files (HTML2PDF.it chooses an alternative font, which can be quite different).

Please consult the documentation of your operating system about information about how to install missing fonts. For Debian, installing **ttf-mscorefonts-installer** can solve the problem; individual fonts (.otf) can be installed in /usr/local/share/fonts.