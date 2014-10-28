## Single Sign On

Login to LMS has to go through auth.pilvivayla.fi. Only one login needed from user.

Instructions and info about SSO [here](https://github.com/koulutuksenpilvivayla/pilvivayla-development/wiki/EduCloud-SSO).

## LMS api

LMS will pick purchases with own API, which returns list of items teacher has purchased from bazaar. This contains metadata of purchases, and a link to CMS, where material can be used during the class. 

[LMS API definition](https://github.com/koulutuksenpilvivayla/pilvivayla-basaari/wiki/LMS-Basaar-API-Definition)

## Link to Basaar

LMS should provide link to bazaar. (At the moment demo.pilvivayla.fi)

## Authentication for SSO 

Educloud's [SSO](https://github.com/koulutuksenpilvivayla/pilvivayla-development/wiki/EduCloud-SSO) allows to login with Facebook, Twitter, LinkedIN or with MePIN. Since there are small children in the pilot who can't have social media accounts, we children needs to be identified in other way. MePIN is one option with USB token, but since there are so many pilot schools, MePIN usb token can't be offered to everyone.

One option is to log in with LMS user IDs. At the moment JWT is under a work with pedal.net and Dream School is preparing on SAML2 IDP.