Another Romanian-market INT200 image, with the same COMUNICI MAI MULT CU CARTELA DE 15 RON banner as R4R1C.
The code is byte-for-byte identical to R4R1C (everything from 0x800 on, vectors and checksum area included).
Only the first 2 KB of the decoded image differ: the stored dial plan at 0x400 (32 entries here, 25 in R4R1C)
and some data around it. The chip holds whatever plan the dumped phone was provisioned with.
Where it was dumped from is not recorded.
