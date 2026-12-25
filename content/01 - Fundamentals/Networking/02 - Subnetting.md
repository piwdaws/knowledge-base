# Subnetting

## Binary basics
- Place values: `128 64 32 16 8 4 2 1`
- Decimal to binary: left to right, write 1 if number >= place value (then subtract), else 0. Always 8 digits.
- Binary to decimal: add the place values under the 1s.
- Check: add the 1-columns back up to the original number.
- `11111111` = 255, the max octet value.

## Masks
- Mask = 1s then 0s. **1s = network bits, 0s 
= host bits.** Total always 32.
- Prefix (/26) = count of 1s.

| Prefix | Last octet | Binary | Block size | Usable hosts |
|---|---|---|---|---|
| /24 | 0 | 00000000 | 256 | 254 |
| /25 | 128 | 10000000 | 128 | 126 |
| /26 | 192 | 11000000 | 64 | 62 |
| /27 | 224 | 11100000 | 32 | 30 |
| /28 | 240 | 11110000 | 16 | 14 |
| /29 | 248 | 11111000 | 8 | 6 |
| /30 | 252 | 11111100 | 4 | 2 |

## Formulas
- Usable hosts = 2^(host bits) - 2
- Block size = 256 - (mask value of the **interesting octet**)
- Interesting octet = the one that's partly 1s and partly 0s. It comes from the **mask**, never from the IP.

## 4-step routine for any IP/prefix
1. Build the mask, find the interesting octet
2. Block size = 256 - mask value
3. Find the block the IP falls in (list multiples of block size). **Network** = block start, later octets set to 0.
4. **Broadcast** = next block start - 1, later octets set to 255. **Usable** = network + 1 to broadcast - 1.

Checks: network address must be a multiple of the block size. Last block of an octet ends at 255. Count of usable range must match 2^n - 2.

Example: `172.16.45.200/20` gives mask 255.255.240.0, block 16 in 3rd octet, 45 is in 32-47, network `172.16.32.0`, broadcast `172.16.47.255`, usable `.32.1` to `.47.254`, 4094 hosts.

## Requirements to prefix
Find the smallest n with 2^n - 2 >= hosts needed. Prefix = 32 - n. Test the failing case too (500 hosts: 8 bits gives 254, too small; 9 bits gives 510, so /23).

## Splitting a network
Borrow n host bits to get 2^n subnets. Prefix goes up by n.
Example: `192.168.1.0/24` into 4 subnets means borrow 2 bits, /26, block 64: `.0-.63`, `.64-.127`, `.128-.191`, `.192-.255`.

## Same subnet?
Same network address means same subnet. Different blocks means different subnets, so traffic needs a router.

## Private ranges
`10.0.0.0/8`, `172.16.0.0/12` (172.16 to 172.31), `192.168.0.0/16`

## Common mistakes
- First usable host is network + 1, not the previous broadcast
- Last usable host is broadcast - 1
- Not finding the block before writing addresses
- Reusing the previous answer instead of recomputing