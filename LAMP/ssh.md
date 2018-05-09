ssh-keygen -t rsa
ssh-copy-id user@104.197.99.235
ssh-copy-id khensolomon@104.197.99.235
cat ~/.ssh/id_rsa.pub | ssh khensolomon@104.197.99.235 "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"


ssh -i ~/.ssh/id_rsa khensolomon@104.197.99.235

ssh -i khensolomon@104.197.99.235
cat ~/.ssh/id_rsa.pub | ssh khensolomon@104.197.99.235 "cat >> ~/.ssh/authorized_keys"

cat ~/.ssh/tmp.pub

nano ~/.ssh/id_rsa.pub
sudo nano ~/.ssh/authorized_keys


nano ~/.ssh/id_rsa.pub


nano ~/.ssh/id_rsa.pub

nano ~/.ssh/id_rsa.pub

nano ~/.ssh/id_rsa.pub


nano ~/.ssh/id_rsa.pub


ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDWY+tTJqEHw+jQ8s5yoY6XsQ49O5t6frvX84PIX/DFh1WOCKDuWt5r+rSeEu/t+nDntA+L32cs1bsdpjK4VT36szhpAiaDSqV1ntpYm1uynXDigshqnXkU6nedXXAVeyewGKwaxOwEzJz8l2WFgYJ1KN3C1WSNUN7fxdjfQ/6hJ5YpALoENVw4EbK8nlL5yTgsB7p5oZ06vUqBWL7rrvsmmm5+p8P+71lVW9klMIgm78g3ABBE4xs7FJOaRBXH2BcRRdyyATA2XXCN3p6ER0GjR3aCb1kb1yzjicSgh4oUnap69UEfacax1fsxLg9tQAkHfQBpdgdGDVdkaaQXVQVf khensolomon


ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCgecoEndto/zEW708X1S5xD84eoOSHf8UDgBjo7fMxvvk7xUSGNp39A5hPb5Q8SALY1wdCBXBHEduluqajxbshM7NziL7eEnsQlpiAkbvdGx1vXrjNJFs7U5BTXXnNbhz0Pa7H3FfQmhVzSHY33tybSxBlUCAmThFIFZD8mrBosrGIpBXd7tsX9xKF6vhC9xPQpbkW/uTpO0TbTu4x0arVZYkTOqdy04CT0CrFy9+qvuYoj64RZ4/jHrAOSv1uNCLXe/Db+XQ0VTp0AyNeQkqvgPOP/HAzIieggKq5ULGjZEdVnNMrHOL/Hq/LAcLDH615C15KKBy0TzXWBTwVCTdH khensolomon