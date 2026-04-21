pip3 install dhcpkit\_vpp

<http://dhcpkit.readthedocs.io/en/stable/config/map-e.html>
<http://dhcpkit.readthedocs.io>
<http://dhcpkit-vpp.readthedocs.io>

<logging>

```
   <console>
       level debug
   </console>
```

</logging>

user sander

control-socket ipv6-dhcpd.sock
pid-file ipv6-dhcpd.pid

allow-rapid-commit no
rapid-commit-rejections no

<listen-vpp /home/sander/dhcpkit/client\_socket>

```
   api-definitions /home/sander/vpp/build-root/install-vpp_debug-native/
   namespace-prefix foo
```

```
   <vpp-interface tap-0 />
```

</listen-vpp>
