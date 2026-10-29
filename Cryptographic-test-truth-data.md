Some sources of test truth are from the BPSec COSE draft itself in [Appendix A](https://www.ietf.org/archive/id/draft-ietf-dtn-bpsec-cose-17.html#appendix-A), which are produced from automated scripts from the [document source repository](https://github.com/BrianSipos/dtn-bpsec-cose/tree/main/src). Other sources are from CCSDS test data which is maintained for a draft BPSec blue book, which is not yet published.

## Manual Processing

Other test cases can be reproduced outside of BSL by using a combination of Python libraries and shell tools, similar to how the documentation truth data was produced. They python library [`cryptography`](https://pypi.org/project/cryptography/) can perform cryptographic processing, and the libraries [`cbor2`](https://pypi.org/project/cbor2/) and [`cbor-diag`](https://pypi.org/project/cbor-diag/) act as CBOR codecs as well as the shell tools provided by Ruby gem [`cbor-diag`](https://rubygems.org/gems/cbor-diag).

An example python script which can process a COSE_Mac0 operation to reproduce the example in [Appendix A.1](https://www.ietf.org/archive/id/draft-ietf-dtn-bpsec-cose-17.html#appendix-A.1) is the following:
```py
from cryptography.hazmat.primitives import hashes, hmac
from cbor_diag import diag2cbor

# TBD
```