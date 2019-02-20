## plan
 - long term: a parallel tcpip stack (like zygos/IX/mTCP)
 - short term: a tcpip stack support real NICs and apps.

## 2019.02.19
 - zqy: analyze: 
   - https://github.com/m-labs/smoltcp
   - https://github.com/linpingchuan/usrnet
   - https://github.com/faern/librips 
   - http://www.saminiir.com/lets-code-tcp-ip-stack-1-ethernet-arp/
   - 以及biscuit 中的tcp/ip stack, mtcp, zygos.
 - zqy: try to run and test performance of simple net app on rcore x86-64

## before 2019.02.19
 - cjj: ported smoltcp on rcore
 - cjj: added virtio net deivce driver on rcore