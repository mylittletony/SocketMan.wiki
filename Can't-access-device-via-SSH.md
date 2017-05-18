Stuff happens, perhaps you locked yourself out but can still send jobs.

Voila:

```
printf "config rule \n\toption src\t\twan \n\toption dest_port\t22 \n\toption target\t\tACCEPT \n\toption proto\t\ttcp \n" >> /etc/config/firewall && /etc/init.d/firewall restart 
```

Use from the payloads screen in CT.