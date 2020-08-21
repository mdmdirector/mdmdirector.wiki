Currently MicroMDM issues Certificates for by default for 1 year, this is shorter than most hardware lifecycles so there is a risk that your machine becomes unmanageable after the certificate expires. 

`MdmDirector` addresses this issue by checking the validity of each certificate on the device check-in and can renew this if it is properly configured.

In order to enable this feature, you must have a copy of your `EnrollmentProfile.mobileconfig` from the `MicroMDM` server on the server or service running MdmDirector and pass the `-enrollment-profile` flag at runtime. 

To obtain your `EnrollmentProfile.mobileconfig` run the following command and replace the endpoint for your servers URL.

```
curl -o EnrollmentProfile.mobileconfig https://mdm.foo.company/mdm/enroll
```

Once you have the `EnrollmentProfile.mobileconfig` add the appropriate runtime flag to `MdmDirector` pointing to the file you have created.

```sh
-enrollment-profile=/opt/mdmdirector/EnrollmentProfile.mobileconfig 
``` 

Additionally you can choose when you wish the certificate to be renewed, the default is 180 days before expiry however this can also be configured via `-scep-cert-min-validity` flag which is the number of days at which the SCEP certificate has remaining before the enrollment profile is re-sent. (default: 180) 

such as 

```sh
-scep-cert-min-validity=360
```