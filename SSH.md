## Generate SSH Key Pair 

To generate a new SSH key, the following can be run from a bash window:

```
ssh-keygen -t rsa -b 2048
```

* Enter a suitable filename and location
* Specify a passphrase

## Add SSH Key to Azure VM

After generating the SSH key pair, you need to add the public key to your Azure VM. You can do this through the Azure Portal. Go to your VM's page, click on "Settings," then "SSH public key," and add your public key.