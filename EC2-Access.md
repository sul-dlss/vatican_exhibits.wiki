* Clone terraform-aws
* `ssh -i terraform-aws/assets/terraform vatican-dev.sul.stanford.edu`
* ERROR: `Permissions 0644 for 'terraform-aws/assets/terraform' are too open.`
  * Fix: `chmod 600 terraform-aws/assets/terraform`