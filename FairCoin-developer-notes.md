This document summarizes the technical parameters of the FairCoin protocol. The source code of the official core client is available here: https://github.com/faircoin/faircoin2

## Mainnet parameters:

*       Param                 character    decimal    hexadecimal
*     Address header             f 	     95 	 0x5f
*     P2SH header                F 	     36 	 0x24
*     WIF-prefix uncompressed    8 	     223 	 0xdf
*     WIF-prefix compressed     a, Z         223         0xdf
***

* BIP32 extended public key (xpub):    0x0488b21e
* BIP32 extended private key (xpriv):  0x0488ade4
* P2P-network default port:            40404
* RPC default port:                    40405
* Genesis block hash:                  beed44fa5e96150d95d56ebd5d2625781825a9407a5215dd7eda723373a0a1d7
* Genesis transaction hash:            7c27ade2c28e67ed3077f8f77b8ea6d36d4f5eba04c099be3c9faa9a4a04c046
* Network frame start magic bytes:     0xfa, 0xbf, 0xb5, 0xda
* Checkpoints (as of version V.2.x.x): beed44fa5e96150d95d56ebd5d2625781825a9407a5215dd7eda723373a0a1d7

## Testnet parameters

*       Param               character    decimal    hexadecimal
*     Address header           m, n 	   111 	       0x6f
*     P2SH header              2 	   196 	       0xc4
*     WIF-prefix uncompressed  9 	   239 	       0xef
*     WIF-prefix compressed    c 	   239 	       0xef
***

* BIP32 extended public key (tpub):   0x043587cf
* BIP32 extended private key (tpriv): 0x04358394
* P2P-network default port:           41404
* RPC default port:                   41405
* Genesis block hash:                 42327d5edf3cbb75bb139ec78bd62e517f14d7cbad451e4778741b6b4c1dfbc6
* Genesis transaction hash:           7c27ade2c28e67ed3077f8f77b8ea6d36d4f5eba04c099be3c9faa9a4a04c046
* Network frame start magic bytes:    0x0c, 0x12, 0x0a, 0x08
* Checkpoints (as of version V.x):