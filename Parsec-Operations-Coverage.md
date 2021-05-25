Please look [here](https://parallaxsecond.github.io/parsec-book/parsec_client/operations/service_api_coverage.html) to check service API coverage by already existing providers.

Please find below table with service API coverage for `cryptoauthlib-provider`.<br>
**Planned** is about an operation being considered part of upcoming release (see also [release plan](https://github.com/RobertDrazkowskiGL/parsec/wiki/Release-Plan-of-Parsec-CryptoAuthLib-provider)).<br>
**In development** is about an operation's implementation being in progress or done.<br>
**Merged** is about an operation's implementation being merged upstream.
| Operation |Planned|In development|Merged| Comments |
|---|:---:|:---:|:---:|---|
|PsaImportKey|✅|✅|✅||
|PsaGenerateKey|✅|✅|✅|The number of keys is limited by hardware: at most 16 (less in practice).|
|PsaDestroyKey|✅|✅|✅||
|PsaExportKey|✅|🚧|:black_square_button:|CryptoAuthLib and underlying hardware do not support exporting private asymmetric (ECC) keys. Symmetric keys can be exported.|
|PsaExportPublicKey|✅|✅|✅||
|PsaHashCompute|✅|✅|✅|CryptoAuthLib and underlying hardware support SHA256 only.|
|PsaHashCompare|✅|✅|✅|See PsaHashCompute for limitations.|
|PsaMacCompute|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaMacVerify|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaCipherEncrypt|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaCipherDecrypt|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaAeadEncrypt|🚧|:black_square_button:|:black_square_button:||
|PsaAeadDecrypt|🚧|:black_square_button:|:black_square_button:||
|PsaSignMessage|✅|✅|✅|See PsaSignHash for limitations.|
|PsaVerifyMessage|✅|✅|✅|See PsaSignHash for limitations.|
|PsaSignHash|✅|✅|✅|Only ECDSA signature with SHA256 hashing is supported by CryptoAuthLib and underlying hardware.|
|PsaVerifyHash|✅|✅|✅|See PsaSignHash for limitations.|
|PsaAsymmetricEncrypt|:x:|:x:|:x:|CryptoAuthLib and underlying hardware do not support asymmetric encryption or decryption. Asymmetric algorithm (ECC only) can be used for anything else (signing, verifying or key agreement), just not for encryption|
|PsaAsymmetricDecrypt|:x:|:x:|:x:|See PsaAsymmetricEncrypt for limitations.|
|PsaRawKeyAgreement|:black_square_button:|:black_square_button:|:black_square_button:||
|PsaGenerateRandom|✅|✅|✅||

Legend<br>
&ensp;🚧 Work in progress. <br>
&ensp;:black_square_button: Not implemented, but it is planned to be implemented.<br>
&ensp;:x: Will not be implemented, see **Comments** column with "why not" explanation.<br>
&ensp;✅ Implemented; if there are restrictions, see **Comments** column.<br>