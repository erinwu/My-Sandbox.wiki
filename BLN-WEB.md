Commands

    - node_modules/.bin/bower install
    - npm install -g npm (update npm to the latest version)

Upload Product

    - unzip course and upload to s3 bucket for relevant site
    - passing the url to the manifest https://blue-yonder-inc.bluedrop.dev:8000/app/product/create

Function toggle

    - ?ft=assignment-submission
    - ?ft=followers
    - ?ft=learnspace
    - ?ft=i18n
    - ?ft=multilingual
    - ?ft=new-resource-upload
    - ServiceFeatureToggle.isEnabled('resource-attachment-type');
    - scormengine
    - https://blue-yonder-inc.bluedrop.local:8000/app/courses?ft=learnspace

Translation

    - https://bitbucket.org/coursepark/bln-web/commits/2d35ddc7bb35e13494e566082e855c0ab15e8be0

Note:

    - missing ENV for sass, you would need to run grunt config:sass.
    - sudo security add-trusted-cert -d -r trustRoot -k "$HOME/Library/Keychains/login.keychain" "dev/ssl/server.crt"