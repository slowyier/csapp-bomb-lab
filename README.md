# csapp-bomb-lab

cheat sheet for me




phase 1

use objdump -d bomb > bomb.s 
use gdb ./bomb
then set break point at explode_bomb 

i open gdb debug and set to stop at phase_1 , then i see phase_1 assembler code of it 

Breakpoint 2, 0x0000000000400ee0 in phase_1 ()
(gdb) disas phase_1
Dump of assembler code for function phase_1:
=> 0x0000000000400ee0 <+0>:     sub    $0x8,%rsp
   0x0000000000400ee4 <+4>:     mov    $0x402400,%esi ----> this is the set string
   0x0000000000400ee9 <+9>:     call   0x401338 <strings_not_equal>
   0x0000000000400eee <+14>:    test   %eax,%eax
   0x0000000000400ef0 <+16>:    je     0x400ef7 <phase_1+23>
   0x0000000000400ef2 <+18>:    call   0x40143a <explode_bomb>
   0x0000000000400ef7 <+23>:    add    $0x8,%rsp
   0x0000000000400efb <+27>:    ret
End of assembler dump.


seem like it check whether our input is equal to the string they set up , let's see the answer string

(gdb) x/s 0x402400
0x402400:       "Border relations with Canada have never been better."


