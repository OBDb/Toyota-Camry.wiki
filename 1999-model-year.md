Preferred protocol: AUTO, ISO 9141-2

Packet format:

![image](https://github.com/user-attachments/assets/87d9eac4-d09b-4dad-bee8-34537f02b43c)

Checksum calculation is simply the summation of all bytes, excluding the checksum itself, and taking the 0xFF-masked value of the result.

```
> 0100
486B104100BE3EB810C8

> 010D
486B10410D0011

> 010D
486B10410D0011

> 0902
NO DATA

> 0904
NO DATA

> 012F
NO DATA

> 010D
486B10410D0011

> 0101
486B1041010007E52516

> 0102
NO DATA

> 0103
486B104103020009

> 010C
486B10410C0AFE18

> 010C
486B10410C0B112C

> ATDP
AUTO, ISO 9141-2

> 010C
486B10410C0AD4EE
```