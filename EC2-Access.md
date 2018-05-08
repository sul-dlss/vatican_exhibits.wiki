* Clone terraform-aws
* `ssh -i terraform-aws/assets/terraform [CENTOS URL]`
* ERROR: `Permissions 0644 for 'terraform-aws/assets/terraform' are too open.`
  * Fix: `chmod 600 terraform-aws/assets/terraform`