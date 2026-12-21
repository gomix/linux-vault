# systemctl is-failed

 `is-failed` [PATTERN…]  
 Check whether units are failed or system is in degraded state

```
%> systemctl is-failed
degraded
%> systemctl is-failed proc-sys-fs-binfmt_misc.automount
active
%> systemctl is-failed k3s.service
inactive
%> systemctl is-failed csb-cron.service
failed
```