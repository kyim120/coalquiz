**Questions 2, 4, and 5**.

---

# ✅ **Q2 — Repeat Program if User Enters 'y'**

```mips
.data
ask: .asciiz "Enter a number: "
res: .asciiz "You entered "
ask2: .asciiz "\nRepeat [y/n]? "

.text
main:
loop:
li $v0,4
la $a0,ask
syscall

li $v0,5
syscall
move $t0,$v0

li $v0,4
la $a0,res
syscall

li $v0,1
move $a0,$t0
syscall

li $v0,4
la $a0,ask2
syscall

li $v0,12
syscall
beq $v0,'y',loop

li $v0,10
syscall
```

---

# ✅ **Q4 — Compute `s = (a + b) – (c + 101)`**

Program asks user for a, b, c
Then prints result **s**

```mips
.data
msgA: .asciiz "Enter a: "
msgB: .asciiz "Enter b: "
msgC: .asciiz "Enter c: "
msgS: .asciiz "Result s = "

.text
main:
li $v0,4
la $a0,msgA
syscall
li $v0,5
syscall
move $t0,$v0

li $v0,4
la $a0,msgB
syscall
li $v0,5
syscall
move $t1,$v0

li $v0,4
la $a0,msgC
syscall
li $v0,5
syscall
move $t2,$v0

add $t3,$t0,$t1
addi $t4,$t2,101
sub $t5,$t3,$t4

li $v0,4
la $a0,msgS
syscall

li $v0,1
move $a0,$t5
syscall

li $v0,10
syscall
```

---

# ✅ **Q5 — Input Two Integers & Print `equal` or `not equal`**

```mips
.data
ask1: .asciiz "Enter first number: "
ask2: .asciiz "Enter second number: "
eq: .asciiz "equal"
neq: .asciiz "not equal"

.text
main:
li $v0,4
la $a0,ask1
syscall

li $v0,5
syscall
move $t0,$v0

li $v0,4
la $a0,ask2
syscall

li $v0,5
syscall
move $t1,$v0

beq $t0,$t1,printEqual

li $v0,4
la $a0,neq
syscall
li $v0,10
syscall

printEqual:
li $v0,4
la $a0,eq
syscall
li $v0,10
syscall
```

---
