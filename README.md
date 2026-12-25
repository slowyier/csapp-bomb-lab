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

enter this into input and get to phase 2

assembly for phase 2 

0000000000400efc <phase_2>:
  400efc:	55                   	push   %rbp
  400efd:	53                   	push   %rbx
  400efe:	48 83 ec 28          	sub    $0x28,%rsp
  400f02:	48 89 e6             	mov    %rsp,%rsi
  400f05:	e8 52 05 00 00       	call   40145c <read_six_numbers>
  400f0a:	83 3c 24 01          	cmpl   $0x1,(%rsp)
  400f0e:	74 20                	je     400f30 <phase_2+0x34>
  400f10:	e8 25 05 00 00       	call   40143a <explode_bomb>
  400f15:	eb 19                	jmp    400f30 <phase_2+0x34>
  400f17:	8b 43 fc             	mov    -0x4(%rbx),%eax
  400f1a:	01 c0                	add    %eax,%eax
  400f1c:	39 03                	cmp    %eax,(%rbx)
  400f1e:	74 05                	je     400f25 <phase_2+0x29>
  400f20:	e8 15 05 00 00       	call   40143a <explode_bomb>
  400f25:	48 83 c3 04          	add    $0x4,%rbx
  400f29:	48 39 eb             	cmp    %rbp,%rbx
  400f2c:	75 e9                	jne    400f17 <phase_2+0x1b>
  400f2e:	eb 0c                	jmp    400f3c <phase_2+0x40>
  400f30:	48 8d 5c 24 04       	lea    0x4(%rsp),%rbx
  400f35:	48 8d 6c 24 18       	lea    0x18(%rsp),%rbp
  400f3a:	eb db                	jmp    400f17 <phase_2+0x1b>
  400f3c:	48 83 c4 28          	add    $0x28,%rsp
  400f40:	5b                   	pop    %rbx
  400f41:	5d                   	pop    %rbp
  400f42:	c3                   	ret

  i don't know what's going on so i use online decomplier instead  

  int64_t phase_2(char* arg1)
{
    int32_t var_38;
    read_six_numbers(arg1, &var_38);
    
    if (var_38 != 1)
    {
        explode_bomb();
        /* no return */
    }
    
    void var_34;
    int32_t* i = &var_34;
    void var_20;
    int32_t result;
    
    do
    {
        result = i[-1] * 2;
        
        if (*i != result)
        {
            explode_bomb();
            /* no return */
        }
        
        i = &i[1];
    } while (i != &var_20);
    
    return result;
}

so they read 6 number on a line, 1st number has to be 1 and double itself on the next number so the answer must be 1 2 4 8 16 32
enter and get to phase 3

phase 3


assembly 

0000000000400f43 <phase_3>:
  400f43:	48 83 ec 18          	sub    $0x18,%rsp
  400f47:	48 8d 4c 24 0c       	lea    0xc(%rsp),%rcx
  400f4c:	48 8d 54 24 08       	lea    0x8(%rsp),%rdx
  400f51:	be cf 25 40 00       	mov    $0x4025cf,%esi
  400f56:	b8 00 00 00 00       	mov    $0x0,%eax
  400f5b:	e8 90 fc ff ff       	call   400bf0 <__isoc99_sscanf@plt>
  400f60:	83 f8 01             	cmp    $0x1,%eax
  400f63:	7f 05                	jg     400f6a <phase_3+0x27>
  400f65:	e8 d0 04 00 00       	call   40143a <explode_bomb>
  400f6a:	83 7c 24 08 07       	cmpl   $0x7,0x8(%rsp)
  400f6f:	77 3c                	ja     400fad <phase_3+0x6a>
  400f71:	8b 44 24 08          	mov    0x8(%rsp),%eax
  400f75:	ff 24 c5 70 24 40 00 	jmp    *0x402470(,%rax,8)
  400f7c:	b8 cf 00 00 00       	mov    $0xcf,%eax
  400f81:	eb 3b                	jmp    400fbe <phase_3+0x7b>
  400f83:	b8 c3 02 00 00       	mov    $0x2c3,%eax
  400f88:	eb 34                	jmp    400fbe <phase_3+0x7b>
  400f8a:	b8 00 01 00 00       	mov    $0x100,%eax
  400f8f:	eb 2d                	jmp    400fbe <phase_3+0x7b>
  400f91:	b8 85 01 00 00       	mov    $0x185,%eax
  400f96:	eb 26                	jmp    400fbe <phase_3+0x7b>
  400f98:	b8 ce 00 00 00       	mov    $0xce,%eax
  400f9d:	eb 1f                	jmp    400fbe <phase_3+0x7b>
  400f9f:	b8 aa 02 00 00       	mov    $0x2aa,%eax
  400fa4:	eb 18                	jmp    400fbe <phase_3+0x7b>
  400fa6:	b8 47 01 00 00       	mov    $0x147,%eax
  400fab:	eb 11                	jmp    400fbe <phase_3+0x7b>
  400fad:	e8 88 04 00 00       	call   40143a <explode_bomb>
  400fb2:	b8 00 00 00 00       	mov    $0x0,%eax
  400fb7:	eb 05                	jmp    400fbe <phase_3+0x7b>
  400fb9:	b8 37 01 00 00       	mov    $0x137,%eax
  400fbe:	3b 44 24 0c          	cmp    0xc(%rsp),%eax
  400fc2:	74 05                	je     400fc9 <phase_3+0x86>
  400fc4:	e8 71 04 00 00       	call   40143a <explode_bomb>
  400fc9:	48 83 c4 18          	add    $0x18,%rsp
  400fcd:	c3                   	ret

again ,  i don't know what im looking at so i use decompiler 

int64_t phase_3(char* arg1)
{
    int32_t var_10;
    int32_t var_c;
    
    if (__isoc99_sscanf(arg1, "%d %d", &var_10, &var_c) <= 1) 
    {
        explode_bomb();
        /* no return */
    }
    
    if (var_10 > 7) // if the first number is out of range 7 we're gonna get bomb
    {
        explode_bomb();
        /* no return */
    }
    
    int32_t result;
    
    switch (var_10) // check case follow first number value
    {
        case 0:
        {
            result = 0xcf; // set result to be value of 0xcf which is 207
            break;
        }
        case 1:
        {
            result = 0x137;
            break;
        }
        case 2:
        {
            result = 0x2c3;
            break;
        }
        case 3:
        {
            result = 0x100;
            break;
        }
        case 4:
        {
            result = 0x185;
            break;
        }
        case 5:
        {
            result = 0xce;
            break;
        }
        case 6:
        {
            result = 0x2aa;
            break;
        }
        case 7:
        {
            result = 0x147;
            break;
        }
    }
    
    if (result == var_c) // check if result match secound value
        return result;
    
    explode_bomb();
    /* no return */
}

so in this code it read 2 decimal number , check if first number is in range 0 - 7 and it set right answer of second number follow the value of first number , in this case we pick 0 , and it set result to 0xcf which is 207 so the answer is 0 207

phase 4

lets just start with decompiled to not waste anyone time here

int64_t phase_4(char* arg1)
{
    int32_t var_10;
    int32_t var_c;
    
    if (__isoc99_sscanf(arg1, "%d %d", &var_10, &var_c) != 2 || var_10 > 0xe)
    {
        explode_bomb();
        /* no return */
    }
    
    int32_t result = func4(var_10, 0, 0xe); // it call function func4() so i need to get func4() code too
    
    if (!result && !var_c)
        return result;
    
    explode_bomb();
    /* no return */
}

uint64_t func4(int32_t arg1, int32_t arg2, int32_t arg3)
{
    int32_t rax_1 = arg3 - arg2;
    int32_t rcx_2 = ((rax_1 + (rax_1 >> 0x1f)) >> 1) + arg2;
    
    if (rcx_2 > arg1)
        return func4(arg1, arg2, rcx_2 - 1) * 2;
    
    if (rcx_2 >= arg1)
        return 0;
    
    return func4(arg1, rcx_2 + 1, arg3) * 2 + 1;
}

after roughly figure out what is function 4 turn out it was binary search , and we need to get to this 

 if (!result && !var_c)
        return result;

result must me 0 and so does var_c 
so what ever input need this function to return 0

int32_t result = func4(var_10, 0, 0xe);

so all we do to figure what first value to make binary search return 0  and i figured out it was 7

so answer is 7 0

phase 5


int64_t phase_5(char* arg1)
{
    void* fsbase;
    int64_t rax = *(fsbase + 0x28);
    
    if (string_length(arg1) != 6)
    {
        explode_bomb();
        /* no return */
    }
    
    char var_18[0x6];
    
    for (int64_t i = 0; i != 6; i += 1)
        var_18[i] = *((arg1[i] & 0xf)
            + "maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?");
    
    char var_12 = 0;
    
    if (strings_not_equal(&var_18, "flyers"))
    {
        explode_bomb();
        /* no return */
    }
    
    int64_t result = rax ^ *(fsbase + 0x28);
    
    if (!result)
        return result;
    
    __stack_chk_fail();
    /* no return */
}


i think it need me to put in 6 char , and take each ascii value then it mod by 16 
take the remainder out as index to pick char inside maduiersnfotvbyl which need to equal flyers

here my solution 

table = "maduiersnfotvbyl"
target = "flyers"

ans = ""
for ch in target:
    idx = table.index(ch)
    for c in range(ord("a"), ord("z") + 1):
        if (c & 0xf) == idx:
            ans += chr(c)
            break

print(ans)

get : ionefg



phase 6


int64_t phase_6(char* arg1)
{
    int32_t var_78[0x6];
    int32_t (* r13)[0x6] = &var_78;
    read_six_numbers(arg1, &var_78);
    int32_t i_5 = 0;
    
    while (true)
    {
        if (*r13 - 1 > 5)
        {
            explode_bomb();
            /* no return */
        }
        
        i_5 += 1;
        
        if (i_5 == 6)
            break;
        
        int32_t i = i_5;
        
        do
        {
            if (*r13 == var_78[i])
            {
                explode_bomb();
                /* no return */
            }
            
            i += 1;
        } while (i <= 5);
        
        r13 = &(*r13)[1];
    }
    
    int32_t (* i_1)[0x6] = &var_78;
    void var_60;
    
    do
    {
        *i_1 = 7 - *i_1;
        i_1 = &(*i_1)[1];
    } while (i_1 != &var_60);
    
    int32_t* var_58;
    
    for (int64_t i_2 = 0; i_2 != 0x18; i_2 += 4)
    {
        int32_t rcx_1 = *(&var_78 + i_2);
        void* rdx_2;
        
        if (rcx_1 <= 1)
            rdx_2 = &node1;
        else
        {
            int32_t rax_5 = 1;
            rdx_2 = &node1;
            
            do
            {
                rdx_2 = *(rdx_2 + 8);
                rax_5 += 1;
            } while (rax_5 != rcx_1);
        }
        
        *(&var_58 + (i_2 << 1)) = rdx_2;
    }
    
    int32_t* rbx_1 = var_58;
    void var_50;
    int64_t* rax_6 = &var_50;
    int32_t* rcx_2 = rbx_1;
    int32_t* rdx_3;
    
    while (true)
    {
        rdx_3 = *rax_6;
        *(rcx_2 + 8) = rdx_3;
        rax_6 = &rax_6[1];
        int64_t __saved_rbx;
        
        if (rax_6 == &__saved_rbx)
            break;
        
        rcx_2 = rdx_3;
    }
    
    *(rdx_3 + 8) = 0;
    int32_t i_4 = 5;
    int32_t result;
    int32_t i_3;
    
    do
    {
        result = **(rbx_1 + 8);
        
        if (*rbx_1 < result)
        {
            explode_bomb();
            /* no return */
        }
        
        rbx_1 = *(rbx_1 + 8);
        i_3 = i_4;
        i_4 -= 1;
    } while (i_3 != 1);
    return result;
}

pretty long function , let's see
1. it reads 6 unique numbers from 1 to 6 (no duplicates allowed)

2. then it flips every number to 7-x (1-6, 2-5,3-4)

3. then it grabs node1–node6 from a linked list using those flipped numbers as the order

4. then it re-links the list in that order 
finally, it checks that the node values are sorted biggest to smallest 

so i need the value from nodes 

x/24dw &node1

Reading symbols from ./bomb...
(gdb) x/24dw &node1
0x6032d0 <node1>:       332     1       6304480 0
0x6032e0 <node2>:       168     2       6304496 0
0x6032f0 <node3>:       924     3       6304512 0
0x603300 <node4>:       691     4       6304528 0
0x603310 <node5>:       477     5       6304544 0
0x603320 <node6>:       443     6       0       0

after calcultion

4 3 2 1 6 5

is my last answer



all answer is in answer.txt 

[vali@vali bomb]$ ./bomb < answer.txt
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!