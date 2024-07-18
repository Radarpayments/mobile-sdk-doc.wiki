## Project modules diagram

![payment_sdk_modules](https://github.com/Radarpayments/mobile-sdk-doc/blob/master/images/payment_sdk_modules.png)

## SDK Core

**Use if you need only a token with data passed as parameters**

* Token generation (Payment string Processor, RSA Cipher)
* Validators (Order Number, Card Number, Card Holder, Card Expiry, Card BindingId, PubKey)
* Models (CardInfo, CardParams, ExpiryDate, Key, ParamField, BindingParams)

## SDK Payment

**Uses if you need whole cycle of payment**

* Performs a full payment cycle using data from the payment gateway API

## SDK ThreeDS

**Use if you need to accept 3DS transactions**

* 3DS v.2 support