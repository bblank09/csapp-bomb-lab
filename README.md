# CSAPP Bomb Lab

นายสุภโชค จุลอุภัย 6710504425


## Phase 1: String Comparison

### 1. Analysis

ใช้คำสั่ง `disassemble phase_1` เพื่อวิเคราะห์คำสั่ง Assembly ของฟังก์ชัน phase_1

พบคำสั่ง `mov $0x402400,%esi` ซึ่งนำ Address ของข้อความที่ใช้เปรียบเทียบมาเก็บใน Register ESI จากนั้นเรียกฟังก์ชัน `strings_not_equal` เพื่อเปรียบเทียบข้อความที่ผู้ใช้ป้อนกับข้อความที่กำหนดไว้

คำสั่ง `test %eax,%eax` ใช้ตรวจสอบค่าที่ฟังก์ชันส่งกลับ หากมีค่าเป็น 0 คำสั่ง `je` จะกระโดดข้ามการเรียกฟังก์ชัน `explode_bomb` ทำให้ผ่านด่านได้

### 2. GDB Commands

- `disassemble phase_1` : แสดงคำสั่ง Assembly
- `break phase_1` : กำหนดจุดหยุดที่ฟังก์ชัน phase_1
- `break explode_bomb` : กำหนดจุดหยุดที่ฟังก์ชัน explode_bomb
- `x/s 0x402400` : อ่านข้อความจากตำแหน่งหน่วยความจำที่พบ ได้ข้อความ `Border relations with Canada have never been better.` ซึ่งเป็นข้อความที่โปรแกรมใช้เปรียบเทียบ จึงนำมาเป็นคำตอบ
- `run` : เริ่มการทำงานของโปรแกรม
- `continue` : ให้โปรแกรมทำงานต่อจาก Breakpoint

### 3. Answer

Border relations with Canada have never been better.

### 4. Testing Result

Phase 1 defused. How about the next one?


## Phase 2: Number Sequence

### 1. Analysis

จากการใช้คำสั่ง `disassemble phase_2` พบว่าฟังก์ชัน `read_six_numbers` รับข้อมูลจำนวนเต็มทั้งหมด 6 ตัว

คำสั่ง `cmpl $0x1,(%rsp)` ตรวจสอบว่าตัวเลขตัวแรกมีค่าเท่ากับ 1 จากนั้นโปรแกรมใช้คำสั่ง `mov -0x4(%rbx),%eax` เพื่ออ่านค่าตัวเลขก่อนหน้า และใช้คำสั่ง `add %eax,%eax` เพื่อคูณค่าดังกล่าวด้วย 2

โปรแกรมเปรียบเทียบผลลัพธ์กับตัวเลขปัจจุบันผ่านคำสั่ง `cmp %eax,(%rbx)` และวนซ้ำเพื่อตรวจสอบตัวเลขจนครบทั้ง 6 ตัว

ดังนั้นตัวเลขตัวแรกต้องเป็น 1 และตัวเลขแต่ละตัวถัดไปต้องมีค่าเป็นสองเท่าของตัวก่อนหน้า

### 2. GDB Commands

- `disassemble phase_2` : แสดงคำสั่ง Assembly ของ Phase 2 เพื่อวิเคราะห์เงื่อนไขและการวนซ้ำ ส่วนสำคัญที่พบคือ

```
400f0a: cmpl   $0x1,(%rsp)
400f17: mov    -0x4(%rbx),%eax
400f1a: add    %eax,%eax
400f1c: cmp    %eax,(%rbx)
```

บรรทัดแรกบอกว่าตัวเลขตัวแรกคือ 1 ส่วนสามบรรทัดถัดมาคือการนำตัวก่อนหน้ามาคูณ 2 แล้วเทียบกับตัวปัจจุบัน จึงคำนวณต่อได้เป็น 2, 4, 8, 16 และ 32

- `run answers.txt` : ทดสอบคำตอบที่บันทึกไว้ในไฟล์

### 3. Answer

1 2 4 8 16 32


### 4. Testing Result

That's number 2. Keep going!


## Phase 3: Switch Case and Jump Table

### 1. Analysis

จากการใช้คำสั่ง `disassemble phase_3` พบว่าฟังก์ชัน `sscanf` ใช้ Format String เป็น `%d %d` จึงต้องรับข้อมูลจำนวนเต็ม 2 ตัว

โปรแกรมตรวจสอบว่าตัวเลขตัวแรกอยู่ในช่วง 0 ถึง 7 จากนั้นใช้คำสั่ง `jmp *0x402470(,%rax,8)` เพื่อเลือกตำแหน่งของเงื่อนไขจาก Jump Table

เมื่อใช้ Index เป็น 0 โปรแกรมจะกระโดดไปยัง Address 0x400f7c ซึ่งมีคำสั่ง `mov $0xcf,%eax` โดยค่า 0xcf ในเลขฐาน 16 เท่ากับ 207 ในเลขฐาน 10

โปรแกรมใช้คำสั่ง `cmp 0xc(%rsp),%eax` เพื่อเปรียบเทียบตัวเลขตัวที่สองกับค่าใน Register EAX หากทั้งสองค่าเท่ากันจะสามารถผ่านด่านได้

### 2. GDB Commands

- `disassemble phase_3` : วิเคราะห์คำสั่ง Assembly
- `x/s 0x4025cf` : ตรวจสอบ Format String ได้ `%d %d` จึงรู้ว่าต้องใส่ตัวเลข 2 ตัว
- `x/8gx 0x402470` : อ่าน Address ทั้ง 8 รายการใน Jump Table โดยรายการแรกคือ `0x400f7c` เป็นตำแหน่งที่จะกระโดดไปเมื่อตัวเลขตัวแรกเป็น 0
- `p/d 0xcf` : แปลงค่าฐาน 16 เป็นฐาน 10 ได้ 207 ซึ่งเป็นตัวเลขตัวที่สอง
- `run answers.txt` : ทดสอบคำตอบ

### 3. Answer

0 207


### 4. Testing Result

Halfway there!


## Phase 4: Recursion and Binary Search

### 1. Analysis

จากการใช้คำสั่ง `disassemble phase_4` พบว่าโปรแกรมรับข้อมูลจำนวนเต็ม 2 ตัว โดยตัวเลขตัวแรกต้องอยู่ในช่วง 0 ถึง 14 และตัวเลขตัวที่สองต้องเท่ากับ 0

โปรแกรมเรียกฟังก์ชัน `func4` โดยส่งตัวเลขตัวแรก พร้อมขอบเขตล่างเป็น 0 และขอบเขตบนเป็น 14

จากการใช้คำสั่ง `disassemble func4` พบว่าฟังก์ชันใช้หลักการ Recursive Binary Search โดยคำนวณค่ากึ่งกลางของช่วงและเปรียบเทียบกับค่าที่ผู้ใช้ป้อน

ค่ากึ่งกลางของช่วงเริ่มต้นคำนวณได้จาก (0 + 14) / 2 = 7 เมื่อกำหนดตัวเลขตัวแรกเป็น 7 ฟังก์ชันจะคืนค่า 0 ทันที ซึ่งตรงกับเงื่อนไขของคำสั่ง `test %eax,%eax`

นอกจากนี้ คำสั่ง `cmpl $0x0,0xc(%rsp)` กำหนดให้ตัวเลขตัวที่สองต้องมีค่าเท่ากับ 0 จึงได้คำตอบเป็น 7 0

### 2. GDB Commands

- `disassemble phase_4` : วิเคราะห์เงื่อนไขของ Phase 4 ส่วนสำคัญที่พบคือ

```
40102e: cmpl   $0xe,0x8(%rsp)
401033: jbe    40103a <phase_4+0x2e>
40104d: test   %eax,%eax
401051: cmpl   $0x0,0xc(%rsp)
```

แปลว่าตัวเลขตัวแรกต้องอยู่ในช่วง 0 ถึง 14 เนื่องจากโปรแกรมใช้คำสั่ง jbe ในการเปรียบเทียบแบบ Unsigned ค่าที่ `func4` คืนมาต้องเป็น 0 และตัวที่สองต้องเป็น 0

- `disassemble func4` : วิเคราะห์การทำงานของฟังก์ชัน Recursive พบว่าถ้าค่ากึ่งกลางเท่ากับตัวเลขที่ใส่ ฟังก์ชันจะคืนค่า 0 โดยไม่เรียกตัวเองต่อ จึงเลือกใช้ 7
- `run answers.txt` : ทดสอบคำตอบ

### 3. Answer

7 0


### 4. Testing Result

So you got that one. Try this one.


## Phase 5: Bitwise AND and Character Mapping

### 1. Analysis

จากการใช้คำสั่ง `disassemble phase_5` พบว่าโปรแกรมตรวจสอบความยาวของข้อความผ่านฟังก์ชัน `string_length` โดยกำหนดให้ข้อความมีความยาว 6 ตัวอักษร

โปรแกรมใช้คำสั่ง `and $0xf,%edx` เพื่อเลือกเฉพาะ 4 บิตล่างของค่า ASCII ของตัวอักษรแต่ละตัว จากนั้นนำผลลัพธ์ไปใช้เป็น Index ของ Lookup Table ที่ Address 0x4024b0

จากการตรวจสอบหน่วยความจำพบว่า Lookup Table คือ `maduiersnfotvbyl` และข้อความเป้าหมายที่ Address 0x40245e คือ `flyers`

เมื่อนำข้อความเป้าหมายมาหาตำแหน่งใน Lookup Table จะได้ Index เป็น 9, 15, 14, 5, 6 และ 7 ตามลำดับ

จึงเลือกตัวอักษร i, o, n, e, f และ g ซึ่งเมื่อทำ Bitwise AND กับ 0x0F จะได้ Index ตรงตามที่ต้องการ และสามารถแปลงเป็นข้อความ flyers ได้

### 2. GDB Commands

- `disassemble phase_5` : วิเคราะห์คำสั่ง Assembly
- `x/s 0x40245e` : อ่านข้อความเป้าหมาย ได้ `flyers`
- `x/16cb 0x4024b0` : อ่านตัวอักษรทั้ง 16 ตัวใน Lookup Table ได้ `maduiersnfotvbyl` แล้วนำมานับตำแหน่งของตัวอักษรในคำว่า flyers
- `x/s 0x4024b0` : ตรวจสอบ Lookup Table ในรูปแบบ String จะมีข้อความอื่นต่อท้ายมาด้วย จึงใช้แค่ 16 ตัวแรก
- `run answers.txt` : ทดสอบคำตอบ

### 3. Answer

ionefg


### 4. Testing Result

Good work! On to the next...


## Phase 6: Linked List and Sorting

### 1. Analysis

จากการใช้คำสั่ง `disassemble phase_6` พบว่าโปรแกรมรับข้อมูลจำนวนเต็ม 6 ตัว โดยตัวเลขทุกตัวต้องอยู่ในช่วง 1 ถึง 6 และไม่สามารถซ้ำกันได้

หลังจากตรวจสอบข้อมูลนำเข้าแล้ว โปรแกรมจะแปลงตัวเลขแต่ละตัวด้วยสมการ y = 7 - x ก่อนนำผลลัพธ์ไปใช้เลือก Node ใน Linked List

จากคำสั่ง `mov $0x6032d0,%edx` พบตำแหน่งหน่วยความจำของ Node เริ่มต้น จึงใช้คำสั่ง `x/24wx 0x6032d0` เพื่อตรวจสอบข้อมูลของทั้ง 6 Nodes

| Node | Hexadecimal Value | Decimal Value |
|---|---|---:|
| 1 | 0x14c | 332 |
| 2 | 0xa8 | 168 |
| 3 | 0x39c | 924 |
| 4 | 0x2b3 | 691 |
| 5 | 0x1dd | 477 |
| 6 | 0x1bb | 443 |

จากคำสั่ง `cmp %eax,(%rbx)` และ `jge` พบว่าโปรแกรมกำหนดให้ Value ของ Node ปัจจุบันต้องมากกว่าหรือเท่ากับ Value ของ Node ถัดไป

เมื่อเรียงลำดับ Value จากมากไปน้อย จะได้ลำดับ Node เป็น 3 4 5 6 1 2

จากนั้นย้อนสมการ x = 7 - y เพื่อหาข้อมูลนำเข้าที่ถูกต้อง จึงได้คำตอบเป็น 4 3 2 1 6 5

### 2. GDB Commands

- `disassemble phase_6` : วิเคราะห์ Assembly และเงื่อนไขการจัดเรียง Linked List
- `x/24wx 0x6032d0` : ตรวจสอบข้อมูลในหน่วยความจำของทั้ง 6 Nodes ในแต่ละแถว ค่าแรกคือ Value ค่าที่สองคือหมายเลข Node และค่าที่สามและค่าที่สี่รวมกันเป็น Pointer ขนาด 64 บิต ซึ่งเก็บ Address ของ Node ถัดไป จึงนำค่าแรกมาเรียงจากมากไปน้อย
- `run answers.txt` : ทดสอบคำตอบทั้งหมด

### 3. Answer

4 3 2 1 6 5


### 4. Testing Result

Congratulations! You've defused the bomb!


## Conclusion

จากการทำ CS:APP Bomb Lab สามารถวิเคราะห์และปลดชนวนระเบิดครบทั้ง 6 Phase ได้สำเร็จโดยใช้ GDB เพื่อวิเคราะห์คำสั่ง Assembly ตรวจสอบ Register และอ่านข้อมูลในหน่วยความจำ

การทดลองนี้ช่วยให้เข้าใจกระบวนการ Reverse Engineering รวมถึงการทำงานของ String Comparison, Loop, Jump Table, Recursion, Bitwise Operation และ Linked List ในระดับ Assembly มากขึ้น

ผลการทดสอบสุดท้าย

```
Congratulations! You've defused the bomb!
[Inferior 1 (process 22721) exited normally]
```
