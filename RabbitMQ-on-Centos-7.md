Allow access though firewall

```
firewall-cmd --permanent --add-port=5672/tcp
firewall-cmd --reload
```

Modify an SELinux Boolean:

```
setsebool -P nisenabled 1
```