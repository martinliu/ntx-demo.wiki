Copy form http://lab.digitalformula.net/calm-lab-3.0/

yum -y update yum -y upgrade

Install NGT (Nutanix Guest Tools) on your CentOS 7 VM. The best instructions for installing and maintaining NGT will always be the official Nutanix documentation. Please see here for full instructions:
Nutanix Guest Tools (NGT) Documentation


yum -y install nano wget bind-utils net-tools   cloud-init

sys-unconfig



SSH to a CVM or cluster IP address:

ssh nutanix@<cvm_or_cluster_ip_address>

Login as normal, then start nuclei:

vm.get CloudInitForCalm include_vmdisk_paths=1

SSH PC_VM  -- nuclei

image.create name=CentOS7-Template image_type=DISK_IMAGE source_uri=nfs://10.120.100.30/NTNX-Container/.acropolis/vmdisk/295b45d0-b8ba-4d52-97ef-54cc5b885af7

