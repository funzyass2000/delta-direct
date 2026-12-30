If you want to verify that this Direct Install I am providing is safe rather than malware, here is the exact process I used to build it. You can follow these same steps to create your own direct install from scratch.

## Instructions:
1. Choose an online IPA signer:
	- https://sign.ipasign.cc/
	- https://sideloading.net/signer/
	- https://signer.apptesters.org/
	- https://iosboom.com/signer
	- https://sign.arcticsign.app/
	- https://swiftsign.dev/pages/signer

3. Download the official unsigned Delta .ipa file from https://deltaexploits.dev/ or https://deltaexploits.gg/ and import it into the signer.

4. Upload a .p12 file along with its matching .mobileprovision file, then enter the .p12 password.
> You can get certificates from Khoindvn's Discord at https://discord.com/invite/cQjuP9TEp3 or from NexSideloading at https://sideloading.net/certificates/

4. Start the signing process and download your newly signed .ipa file once it finishes.

5. Upload the signed .ipa file and a matching .plist manifest file to a host, then format your direct install link like this:

```itms-services://?action=download-manifest&url=URL_FOR_PLIST```
