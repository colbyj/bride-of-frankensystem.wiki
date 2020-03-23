There are two steps to getting BOF to use SSL/HTTPS, getting your Python environment configured properly, and getting a key and certificate that you can use.

Setting up Python
=================
Linux
-----
Doing this on Linux is as simple as executing `pip install pyopenssl`. Prefix the command with `sudo` if you want it to be accessible by all projects on the server.

Windows
-------

* Install the [Microsoft Visual C++ Compiler for Python 2.7](https://www.microsoft.com/en-us/download/details.aspx?id=44266)
* Install a Win32 version of OpenSSL. For example, from [here](https://slproweb.com/products/Win32OpenSSL.html).
* Set some environment variables (Right-click "This PC" -> "Properties" -> "Advanced system settings" -> "Environment Variables")
   * Add `C:\OpenSSL-win32\lib;` To `LIB` (you may have to add `LIB`)
   * Add `C:\OpenSSL-win32\include;` to `INCLUDE` (you may have to add `INCLUDE`)
* run `pip install cryptography`
* run `pip install pyopenssl`
* run `pip install py2-ipaddress`

Note: You may need to update the `flask` and `flask-sqlalchemy` packages. Do this with `pip install <package> --upgrade`.

Generating the Key and Certificate
==================================

The simplest way of doing this, which should only done during development, to to add `ssl_context='adhoc'` as an argument to `app.run(...)`. This dynamically creates a one-time use key and certificate for development purposes. This can only be done if `debug` is set to `True`.

> Follow [this](https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https) tutorial for more details on creating certificates for use with Flask.

For the examples below, we will assume that we want the certificate to be used for the production/live deployment of the experiment. We will set `debug` to `False`, which toggles on the use of the Eventlet server. After this, you can pass in the `keyfile` and `certfile` parameters to enable SSL encryption.

Linux Example
-------------

On Linux a method that seems to work is to use `certbot`. 

Run the following commands:
* `sudo apt-get install software-properties-common`
* `sudo add-apt-repository ppa:certbot/certbot`
* `sudo apt-get update`
* `sudo apt-get install certbot`
* `sudo service apache2 stop`  (Only if apache2 is installed. We need temporary access to port 80.)
* `sudo certbot certonly --standalone --preferred-challenges http -d <domain name>`

Go through the prompts and at the end you will see that some files were created at `/etc/letsencrypt/live/<domain name>`. You will require sudo access to list them; e.g., `sudo ls /etc/letsencrypt/live/<domain name>`.

You can then reference these files from your `run.py` file (and while you're editing it, make sure that `debug=False`).  

This is what the complete `run.py` file looks like (the `pem` files were copied into the same directory as `run.py`):

```python
import os
from BOFS.create_app import create_app

path = os.path.join(os.path.dirname(os.path.abspath(__file__)), "app")
app = create_app(path, '<your_config>.cfg')

if __name__ == '__main__':
    app.debug = False
    app.run('0.0.0.0', port=8000, keyfile='privkey.pem', certfile='fullchain.pem')
```
