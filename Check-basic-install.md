Make Registration test:
```
./test.sh TestRegistration
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-RegistrationTest-OK.png|RegistrationTest]]

Make GUTI Registration test:
```
./test.sh TestGUTIRegistration
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-GUTIRegistrationTest-OK.png|GUTIRegistrationTest]]

Make ServiceRequest test:
```
./test.sh TestServiceRequest
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-ServiceRequestTest-OK.png|ServiceRequestTest]]

Make XnHandover test:
```
./test.sh TestXnHandover
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-XnHandoverTest-OK.png|XnHandoverTest]]

Make Deregistration test:
```
./test.sh TestDeregistration
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-DeregistrationTest-OK.png|DeregistrationTest]]

Make PDUSessionReleaseRequest test:
```bash
./test.sh TestPDUSessionReleaseRequest
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-PDUSessionReleaseRequestTest-OK.png|PDUSessionReleaseRequestTest]]

Make Paging test:
```
./test.sh TestPaging
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-PagingTest-OK.png|PagingTest]]

Make N2Handover test:
```
./test.sh TestN2Handover
```
You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-N2HandoverTest-OK.png|N2HandoverTest]]

Make Non3GPP test:
```
./test.sh TestNon3GPP
```

Make ULCL test:
```
./test_ulcl.sh -om 3 TestRegistration
```

You should see several INFO messages and the last lines should be similar to the following:
[[https://github.com/my5G/my5G-core/blob/master/docs/media/img/my5G-core-ULCLTest-OK.png|ULCLTest]]