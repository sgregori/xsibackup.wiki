On the ESXI SOURCE:
```bash
/usr/lib/vmware/openssh/bin/ssh-keygen
cat /root/.ssh/id_rsa.pub
```

On the ESXI TARGET:
```bash
/etc/ssh/keys-root/authorized_keys
```