# Install dependencies for Debian Jessie (to contribute to elabftw)

`sudo -i`
`cd /opt`
`wget https://pecl.php.net/get/gmagick-1.1.7RC3.tgz`
`tar xfvz gmagick-1.1.7RC3.tgz`
`cd gmagick-1.1.7RC3`
`phpize`
`./configure`
`make`
`make install`

Add the following line to your php.ini:

`extension=gmagick.so`