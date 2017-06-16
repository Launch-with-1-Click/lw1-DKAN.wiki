## DKAN

DKAN for AMI.

## Platform

- Amazon Linux
- httpd 2.4.x
- php 5.6.x
- mysql 5.6.x

## Setup Instruction

First, visit by browser.

- https://${public_hostname}

Please fill box with your instnace_id and push `Next Step` to unlock.

![](./_images/Installation.jpg)

### DKAN Login

After unlock, you can log in by `username: admin` and `password: YOUR_INSTANCE_ID`.

## Manage Service

### httpd process

```
service httpd (start|stop|status)
```

### mysql process

```
service mysqld (start|stop|status)
```

MySQL Admin Login: root / YOUR_INSTANCE_ID


## Upgrade DKAN

Please follow the official documentation below.

http://dkan.readthedocs.io/en/stable/introduction/maintaining.html

The webroot is `/var/www/html`


## Additional Notes

### Using Fast Import Option

From 1.13.3, DKAN provides new parsing option `Fast Import`.

See official document. => http://docs.getdkan.com/en/latest/components/datastore.html#using-the-fast-import-option