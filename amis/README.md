### Build Packer Image
```
packer build -var-file="variables.pkrvars.hcl" .

```
### Run below command to Install packer plugin
```
packer plugins install github.com/hashicorp/amazon
```

### Run below command to Verify
```
packer plugin installed
```

### Expected Output
```
"/home/bobo/.config/packer/plugins/github.com/hashicorp/amazon/packer-plugin-amazon_v1.8.4_x5.0_linux_amd64"
```

### Build Packer Images
```
packer build -var-file="variables.pkrvars.hcl" .