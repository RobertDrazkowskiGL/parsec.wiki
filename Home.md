[Parsec](https://github.com/parallaxsecond/parsec) integration with [Microchip CryptoAuthentication Library](https://github.com/MicrochipTech/cryptoauthlib)

## Progress tracking
### Pull requests
| Title and link | Status |
|---|---|
|[Add new parsec provider using ATECCx08<br> cryptochip via CryptoAuthentication Library](https://github.com/parallaxsecond/parsec/pull/303)|Waiting for feedback from community.<br>A process of submitting new parsec service<br>providers is being discussed.|
### Parsec Operations Coverage
Please look [here](https://parallaxsecond.github.io/parsec-book/parsec_client/operations/service_api_coverage.html) to check service API coverage by already existing providers.

Please find below table with service API coverage for `cryptptoauthlib-provider`.<br>
**Integration status** is about an operation's implementation public availability on github.<br>
**Merge status** is about an operation's implementation being merged upstream.
| Operation |Integration<br>status|Merge<br>status| Comments |
|---|:---:|:---:|---|
|PsaImportKey|:black_square_button:|:black_square_button:||
|PsaGenerateKey|:black_square_button:|:black_square_button:||
|PsaDestroyKey|:black_square_button:|:black_square_button:||
|PsaExportKey|:black_square_button:|:black_square_button:||
|PsaExportPublicKey|:black_square_button:|:black_square_button:||
|PsaHashCompute|:black_square_button:|:black_square_button:|Only SHA256 is supported by CryptoAuthLib|
|PsaHashCompare|:black_square_button:|:black_square_button:||
|PsaMacCompute|:black_square_button:|:black_square_button:||
|PsaMacVerify|:black_square_button:|:black_square_button:||
|PsaCipherEncrypt|:black_square_button:|:black_square_button:||
|PsaCipherDecrypt|:black_square_button:|:black_square_button:||
|PsaAeadEncrypt|:black_square_button:|:black_square_button:||
|PsaAeadDecrypt|:black_square_button:|:black_square_button:||
|PsaSignMessage|:black_square_button:|:black_square_button:||
|PsaVerifyMessage|:black_square_button:|:black_square_button:||
|PsaSignHash|:black_square_button:|:black_square_button:||
|PsaVerifyHash|:black_square_button:|:black_square_button:||
|PsaAsymmetricEncrypt|:black_square_button:|:black_square_button:||
|PsaAsymmetricDecrypt|:black_square_button:|:black_square_button:||
|PsaRawKeyAgreement|:black_square_button:|:black_square_button:||
|PsaGenerateRandom|:black_square_button:|:black_square_button:||

Legend<br>
&ensp;:black_square_button: Not implemented, but it is planned to be implemented.<br>
&ensp;:x: Will not be implemented, see comment column with "why not" explanation<br>
&ensp;✅ Implemented, if there are restrictions, see comment column.<br>