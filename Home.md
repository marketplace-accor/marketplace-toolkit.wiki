Install :
-----------

Dowdload cacert.pem and add the following line to your php.ini 

[curl]
; A default value for the CURLOPT_CAINFO option. This is required to be an
; absolute path.
curl.cainfo = c:/wamp/bin/php/php7.1.16/cacert.pem


Then clone the project using git and install dependencies :

 composer install

Usage :
---------- 

Create shops command :

 php bin/console app:create-shops  <shops.csv> --env=dev|test|prod
