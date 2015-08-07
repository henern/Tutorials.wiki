How to deploy an enterprise IPA?
--------------------------------

### List of you-need-to-have
1. Apple Developer Enterprise Program, $299/year?
2. a file server which supports HTTP, ~~~i think dropbox could be an option.
3. a file server which supports HTTPS, for example github.com :D. 

### How?
1. request a certificate and a provision, from [Apple](https://developer.apple.com/membercenter/index.action), for your app.
2. build your app into an IPA, with the certificate and provision.
3. upload the IPA to the file server, and get a HTTP link to that IPA.
5. download this [plist file](https://github.com/henern/tutorials/blob/master/deploy-enterprise-ipa/sample_enterprise_ipa_deploy.plist), update it with the information of your app.
6. upload the plist file to the HTTPS server, and get a HTTPS link to that plist.
7. deployment is already finished! 
8. now you need a web page, for your users, to install the enterprise IPA, check this [sample-page](https://github.com/henern/tutorials/blob/master/deploy-enterprise-ipa/sample_enterprise_ipa_deploy.html), replace the link with your plist-https-url.     

DONE!


