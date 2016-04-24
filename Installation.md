#### Contents
  - [Ubuntu Script](#ubuntu-script)
  - [Install Mecab](#install-mecab)
  - [Install php-mecab](#install-php-mecab)
  - [Install Limelight](#install-limelight)

#### Ubuntu Script
For Ubuntu users (and likely all Debian based systems), use the script included in this repo to install MeCab and php-mecab.  Script details can be found [here](https://github.com/nihongodera/limelight/wiki/Install-Script). Once the dependencies are installed, [install Limelight](#install-limelight).

#### Install Mecab
Before using Limelight, you must install MeCab and its dictionary files.  Linux users can find MeCab in their distributions repositories.  
For Ubuntu/Debian users:
```
sudo apt-get install mecab mecab-ipadic-utf8
```
Mac OS X users download the [MeCab source](https://mecab.googlecode.com/files/mecab-0.996.tar.gz) and the [dictionary files](https://mecab.googlecode.com/files/mecab-ipadic-2.7.0-20070801.tar.gz) and build the package using Xcode.

Windows users can download the [installer](https://mecab.googlecode.com/files/mecab-0.996.exe).

Additional info can be found [here](https://github.com/nihongodera/php-mecab-documentation#install-mecab).

#### Install php-mecab
The package [php-mecab](https://github.com/rsky/php-mecab) provides MeCab bindings for php.
Linux and Mac users can try [this](https://github.com/nihongodera/php-mecab-documentation/blob/master/install-php-mecab.sh) installation script.
```
sh ./install-php-mecab.sh 
```
If it doesn't work, see [here](https://github.com/nihongodera/php-mecab-documentation#install-php-mecab) for more detailed instructions.

Windows users can install php-mecab like any other php extension.  Check the [php documentation](http://php.net/manual/en/install.windows.extensions.php) for details.

#### Install Limelight
Once MeCab and php-mecab are installed and working, install Limelight through composer.
```
composer require nihongodera/limelight
```
If your MeCab installation requires a dictionary directory to initialize, set it in config.php in the Binding Options section.
```php
'options' => [
    'PhpMecab' => [
        // '-d' => 'path/to/your/dic/directory'
    ]
]
```
For use in Laravel, see the [Laravel support](https://github.com/nihongodera/limelight/wiki/Laravel-Support) page.