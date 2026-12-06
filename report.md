ВМ: compute-vm-2-2-10-ssd-1796569340646 (Ubuntu, 2 vCPU / 2 ГБ RAM)
  - привязана к подсети: subnetwork-319052
  - внутренний IP: 192.168.10.5
  - внешний IP: 81.26.186.116

Подсеть:
  - CIDR: 192.168.10.0/28

## Вывод в терминале:

```
margo-81y4@compute-vm-2-2-10-ssd-1796569340646:~$ hostname
compute-vm-2-2-10-ssd-1796569340646
margo-81y4@compute-vm-2-2-10-ssd-1796569340646:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             192.168.10.5/28 metric 100 fe80::d20d:f6ff:fe2a:a068/64 
```
