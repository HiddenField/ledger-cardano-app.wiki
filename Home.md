# Cardano Ledger App Wiki

## Supported Devices:

* **Nano S** - SE v1.3.1 MU 1.1
* ~~Blue~~ - Not Supported - Will throw exception if loaded. Sorry, did not have one for testing, and not sure they're going to be available going forward. 

## Technical Specification

[Document](https://github.com/HiddenField/ledger-cardano-app/blob/IOHKLE-217-Update_README/doc/cardanoapp.asc)

## Test Script and Error Codes

[Published Google Spreadsheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vS4uWsaVYHxEhyWMeWTzifrnzvPx4BuRCvBRpsFORoN2kEBxr9CQo8O7W8rpGVbQRdQkBGDIdrKYCDT/pubhtml)

## Known issues:

* Transaction signing is limited to 6 x 6, i.e. no more than six inputs or six outputs in any one given transaction.
* Need to generate Cardano Ada addresses on the device in order to counter publicly known attacks [like this](https://news.bitcoin.com/ledger-addresses-man-in-the-middle-attack-that-threatens-millions-of-hardware-wallets/).
* Wallet key derivation algorithms differ between Ledger and Cardano. Need to align derivation. Until then, Daedalus/Cardano user with a Ledger wallet will need a Nano S in order to restore/move funds.
* Fees displayed during transaction signing are always `0.00` currently. Waiting for fee to be sent across with Tx, which will be implemented on the Cardano SL.


## Signing Transaction UI UX Flow

![](https://www.lucidchart.com/publicSegments/view/272b2f2f-4191-4e9a-a8ca-2888f18ea378/image.png)