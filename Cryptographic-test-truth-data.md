Some sources of test truth are from the BPSec COSE draft itself in [Appendix A](https://www.ietf.org/archive/id/draft-ietf-dtn-bpsec-cose-17.html#appendix-A), which are produced from automated scripts from the [document source repository](https://github.com/BrianSipos/dtn-bpsec-cose/tree/main/src). Other sources are from CCSDS test data which is maintained for a draft BPSec blue book, which is not yet published.

## Random Key Generation

To generate a random symmetric key using CLI tools, one option is the `openssl rand` command.
To generate 256 bits of random data (for a symmetric key) run:
```sh
openssl rand -hex $((256 / 8))
```

The Pycose library also allows random generation of asymmetric keys.
One example of generating a P384 COSE key is:
```py
import pycose.keys
import pycose.keys.curves
from cbor_diag import cbor2diag

print(cbor2diag(pycose.keys.EC2Key.generate_key(crv=pycose.keys.curves.P384).encode()))
```

One example of generating a ML-DSA-44 key data for COSE parameters pub (-1) and priv (-2) is:
```py
from cryptography.hazmat.primitives.asymmetric import mldsa
from cryptography.hazmat.primitives.serialization import PrivateFormat, PublicFormat, Encoding, NoEncryption
import base64

key = mldsa.MLDSA44PrivateKey.generate()
print("pub -1: b64'%s'" % base64.urlsafe_b64encode(key.public_key().public_bytes(Encoding.Raw, PublicFormat.Raw)).rstrip(b"=").decode("utf8"))
print("priv -2: h'%s'" % key.private_bytes(Encoding.Raw, PrivateFormat.Raw, NoEncryption()).hex())
```

## Manual Processing

Other test cases can be reproduced outside of BSL by using a combination of Python libraries and shell tools, similar to how the documentation truth data was produced. They python library [`cryptography`](https://pypi.org/project/cryptography/) can perform cryptographic processing, and the libraries [`cbor2`](https://pypi.org/project/cbor2/) and [`cbor-diag`](https://pypi.org/project/cbor-diag/) act as CBOR codecs as well as the shell tools provided by Ruby gem [`cbor-diag`](https://rubygems.org/gems/cbor-diag).

### Example COSE_Mac0 Targeting Payload Block

An example python script which can process a COSE_Mac0 operation to reproduce the example in [Appendix A.1](https://www.ietf.org/archive/id/draft-ietf-dtn-bpsec-cose-17.html#appendix-A.1) is the following.
This script contains assertions which compare against the appendix values, but for a fresh test case there would be no expected data to compare with.

```py
from cryptography.hazmat.primitives import hashes, hmac
from cbor_diag import diag2cbor

data = diag2cbor("""\
[
  "MAC0", / context /
  <<{ / protected /
    1: 6
  }>>,
  << / external_aad /
    [1, "//src/"], / security source /
    {0:0b1, -1:0b1}, / AAD-scope /
    [7, 0, 2, [1, "//dst/svc"], [1, "//src/svc"], [1, "//src/"],
      [813110400000, 0 ], 1000000, h'82a081c9'], / primary-block /
    1, 1, 0, / block-metadata for target /
    '' / additional-protected /
  >>
  h'6568656c6c6f' / payload /
]
""")
print('Data:', data.hex())
assert data.hex() == '84644d41433043a10106584c8201662f2f7372632fa200012001890700028201692f2f6473742f7376638201692f2f7372632f7376638201662f2f7372632f821b000000bd51281400001a000f42404482a081c901010040466568656c6c6f'

skey = bytes.fromhex('3a5c74e32ab4558a99581ec3a816576812aabe895db04494cda25b711d7b5ed4077466e677860648412f1bf8c91d0624')
mac = hmac.HMAC(skey, hashes.SHA384())
mac.update(data)
tag = mac.finalize()
print('MAC tag:', tag.hex())
assert tag.hex() == 'ec8260a38a1a00fef2cd4aae063f50f01c5645e84c6c4893ca895eed44ef60a5f50f9adf5cc5654499b881e589637805'
```

### Example COSE_Mac0 Targeting Primary Block

Another example to produce a COSE_Mac0 operation targeting the primary block with default AAD scope in a BIB with block number 3.

```py
from cryptography.hazmat.primitives import hashes, hmac
from cbor_diag import diag2cbor

data = diag2cbor("""\
[
  "MAC0", / context /
  <<{ / protected /
    1: 6
  }>>,
  <<
    [1, "//src/"], / security source /
    {0:0b1, -1:0b1, -2:0b1}, / AAD-scope /
    [7, 0, 2, [1, "//dst/svc"], [1, "//src/svc"], [1, "//src/"],
      [813110400000, 0 ], 1000000, h'82a081c9'], / primary-block /
    [7, 0, 2, [1, "//dst/svc"], [1, "//src/svc"], [1, "//src/"],
      [813110400000, 0 ], 1000000, h'82a081c9'], / primary-block /
    11, 3, 0
    '' / additional-protected /
  >>,
  <<
    [7, 0, 2, [1, "//dst/svc"], [1, "//src/svc"], [1, "//src/"],
      [813110400000, 0 ], 1000000, h'82a081c9'], / primary-block /
  >>
]
""")
print('Data:', data.hex())
assert data.hex() == '84644d41433043a1010658888201662f2f7372632fa3000120012101890700028201692f2f6473742f7376638201692f2f7372632f7376638201662f2f7372632f821b000000bd51281400001a000f42404482a081c9890700028201692f2f6473742f7376638201692f2f7372632f7376638201662f2f7372632f821b000000bd51281400001a000f42404482a081c90b030040583a890700028201692f2f6473742f7376638201692f2f7372632f7376638201662f2f7372632f821b000000bd51281400001a000f42404482a081c9'

skey = bytes.fromhex('3a5c74e32ab4558a99581ec3a816576812aabe895db04494cda25b711d7b5ed4077466e677860648412f1bf8c91d0624')
mac = hmac.HMAC(skey, hashes.SHA384())
mac.update(data)
tag = mac.finalize()
print('MAC tag:', tag.hex())
assert tag.hex() == '68010e09352d7ecf30735a4f26d4be26842fcac50e81720f59a467354eec3d7fac79a46274c92504f0cd06ab6793a2d9'
```