## Test tool
wrk

# PHP5.4 APC vs OpCode

* APC=off, Opcode=Off
avg : 144.87ms
req/s = 68.80

* APC=off, Opcode=On
avg : 124.76ms
req/s = 78.80

* APC=On, Opcode=Off
avg : 39.3ms
req/s = 1618.01

* APC=On, Opcode=On
avg : 19.18ms
req/s 1629.43

# PHP70RC OpCache

* APC=Not available, Opcode=On
avg : 25.63ms
req/s 1619.53


