ssh-rsa zomi.developer google-ssh {"userName":"khensolomon","expireOn":"12/12/2018"}

104.197.99.235

ssh://khensolomon@104.197.99.235


10.240.0.2

ssh -i ~/.ssh/zomi.developer khensolomon@10.240.0.2

ssh khensolomon@10.240.0.2


ssh -i ~/.ssh/zomi.developer khensolomon@104.197.99.235
ssh -i ~/.ssh/zomi.developer khensolomon@104.197.99.235

ssh -A khensolomon@104.197.99.235
ssh -A khensolomon@104.197.99.235

sftp -o IdentityFile ~/.ssh/zomi.developer khensolomon@104.197.99.235

echo "IdentityFile ~/.ssh/zomi.developer" >> ~/.ssh/config


sftp -o IdentityFile ~/.ssh/zomi.developer khensolomon@104.197.99.235


sudo apt-get update

sudo apt-get install krita

Uninstall:

You can purge the PPA, which also downgrade Krita to its stock version in your Ubuntu release, via command:

sudo apt-get install ppa-purge && sudo ppa-purge ppa:kritalime/ppa