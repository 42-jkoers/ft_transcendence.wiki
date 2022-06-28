# what is 2 factor authentication

## used libraries:
### otplib
to create a secret key unique for every user, and generate the url for the Google authentication
### qrcode
to serve the generated url to the user in a QR code

## step 1: add two-factor authentication to the user entity
* generate a secrete and uri
* update the secrete in the user entity
* generate the QR code and send via response

## step 2: turn on two-factor authentication
* set isTwoFactorAuthEnabled boolean to user data, differentiate the user preference on whether to enable two-factor authentication
* set up endpoint (two-factor-auth/turn-on), enable user to turn on two-factor auth and update isTwoFactorAuthEnabled boolean in database

## step 3: set up final logic on login with two-factor authentication
* first go through login (OAuth), then go through the post request to validate the 2f validation code. 
