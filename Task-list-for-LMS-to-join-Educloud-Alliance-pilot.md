## Single Sign On

Login to LMS has to go through auth.pilvivayla.fi. Only one login needed from user.

Instructions and info about SSO [here](https://github.com/koulutuksenpilvivayla/pilvivayla-development/wiki/EduCloud-SSO).

## LMS api

LMS will pick purchases with own API, which returns list of items teacher has purchased from bazaar. This contains metadata of purchases, and a link to CMS, where material can be used during the class. 

[LMS API definition](https://github.com/koulutuksenpilvivayla/pilvivayla-basaari/wiki/LMS-Basaar-API-Definition)

## Link to Basaar

LMS should provide link to bazaar. (At the moment demo.pilvivayla.fi)

## JWT Token authentication for SSO

Educloud's [SSO](https://github.com/koulutuksenpilvivayla/pilvivayla-development/wiki/EduCloud-SSO) allows to login with Facebook, Twitter, LinkedIN or with MePIN. Since there are small children in the pilot who can't have social media accounts, we children needs to be identified in other way. MePIN is one option with USB token, but since there are so many pilot schools, MePIN usb token can't be offered to everyone.

One option is to log in with LMS user IDs. LMS would provide sign on for SSO with [JWT](https://support.zendesk.com/entries/23675367-Setting-up-single-sign-on-with-JWT-JSON-Web-Token-).
