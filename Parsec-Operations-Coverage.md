Please look [here](https://parallaxsecond.github.io/parsec-book/parsec_client/operations/service_api_coverage.html) to check service API coverage by already existing providers.

Please find below table with service API coverage for `cryptoauthlib-provider`.<br>
**Planned** is about an operation being considered part of upcoming release (see also [here](https://github.com/RobertDrazkowskiGL/parsec/wiki/CryptoAuthLib-provider-for-Parsec-release-plan))<br>
**In development** is about an operation's implementation being in progress or done.<br>
**Merged** is about an operation's implementation being merged upstream.
| Operation |Planned|In development|Merged| Comments |
|---|:---:|:---:|:---:|---|
|PsaImportKey|🚧|:black_square_button:|:black_square_button:||
|PsaGenerateKey|✅|🚧|:black_square_button:|The number of keys is limited by hardware: at most 16 (less in practice).|
|PsaDestroyKey|✅|🚧|:black_square_button:||
|PsaExportKey|🚧|:black_square_button:|:black_square_button:||
|PsaExportPublicKey|🚧|:black_square_button:|:black_square_button:||
|PsaHashCompute|✅|✅|✅|**Only SHA256 is supported by CryptoAuthLib.**|
|PsaHashCompare|✅|✅|✅|See PsaHashCompute for limitations.<br>Submitted in pull request #333|
|PsaMacCompute|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaMacVerify|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaCipherEncrypt|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaCipherDecrypt|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaAeadEncrypt|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaAeadDecrypt|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaSignMessage|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaVerifyMessage|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaSignHash|🚧|:black_square_button:|:black_square_button:||
|PsaVerifyHash|🚧|:black_square_button:|:black_square_button:||
|PsaAsymmetricEncrypt|🚧|:black_square_button:|:black_square_button:|At the moment Parsec seems to support asymmetric encryption with RSA algorithm only, while ATECC supports an asymmetric encryption only with ECC, and only internally, there is no "atcab_" call that could be used for this. Further clarifications are needed.|
|PsaAsymmetricDecrypt|🚧|:black_square_button:|:black_square_button:|See PsaAsymmetricEncrypt for limitations.|
|PsaRawKeyAgreement|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaGenerateRandom|✅|✅|✅||

Legend<br>
&ensp;🚧 Work in progress. <br>
&ensp;:black_square_button: Not implemented, but it is planned to be implemented.<br>
&ensp;:x: Will not be implemented, see **Comments** column with "why not" explanation.<br>
&ensp;✅ Implemented; if there are restrictions, see **Comments** column.<br>