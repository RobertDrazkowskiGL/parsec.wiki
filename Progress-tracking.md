## Pull requests
| Title and link | Status |
|---|---|
|[Add new parsec provider using ATECCx08 cryptochip via CryptoAuthentication Library.](https://github.com/parallaxsecond/parsec/pull/303)|**18-Dec-2020** Waiting for feedback from community. A process of submitting new parsec service providers is being discussed.<br>**04-Jan-2021** A newer version has just been pushed addressing (hopefully) all raised issues<br>**11-Jan-2021** Merged usptream|
|[Add support for PsaHashCompute to CryptoAuthLib provider.](https://github.com/parallaxsecond/parsec/pull/317)|**14-Jan-2021** Pull request submitted. Some comments were raised and are being addressed. A new version comes soon.<br>**21-Jan-2021** Pull request merged upstream.|
|[Parsec PsaGenerateRandom operation implementation for CryptoAuthLib provider.](https://github.com/parallaxsecond/parsec/pull/325)|**22-Jan-2021** Pull request submitted.<br>**27-Jan-2021** Merged.|
|[Parsec PsaHashCompare operation implementation for CryptoAuthLib provider](https://github.com/parallaxsecond/parsec/pull/333)|**02-Feb-2021** Submitted.<br>**10-Feb-2021** Merged.|
## Parsec Operations Coverage
Please look [here](https://parallaxsecond.github.io/parsec-book/parsec_client/operations/service_api_coverage.html) to check service API coverage by already existing providers.

Please find below table with service API coverage for `cryptoauthlib-provider`.<br>
**Development status** is about an operation's implementation being in progress or done.<br>
**Merge status** is about an operation's implementation being merged upstream.
| Operation |Development<br>status|Merge<br>status| Comments |
|---|:---:|:---:|---|
|PsaImportKey|🚧|:black_square_button:||
|PsaGenerateKey|🚧|:black_square_button:|The number of keys is limited by hardware: at most 16 (less in practice).|
|PsaDestroyKey|🚧|:black_square_button:||
|PsaExportKey|🚧|:black_square_button:||
|PsaExportPublicKey|🚧|:black_square_button:||
|PsaHashCompute|✅|✅|**Only SHA256 is supported by CryptoAuthLib.**|
|PsaHashCompare|✅|✅|See PsaHashCompute for limitations.<br>Submitted in pull request #333|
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
|PsaGenerateRandom|✅|✅||

Legend<br>
&ensp;🚧 Work in progress. <br>
&ensp;:black_square_button: Not implemented, but it is planned to be implemented.<br>
&ensp;:x: Will not be implemented, see **Comments** column with "why not" explanation.<br>
&ensp;✅ Implemented; if there are restrictions, see **Comments** column.<br>