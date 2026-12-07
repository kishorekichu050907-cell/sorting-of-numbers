# sorting-of-numbers
## Aim
To write and execute an Assembly Language Program for sorting data in Ascending and  descending order using 8051 microcontroller on Keil software.
---

## Apparatus Required
- Personal Computer  
- Keil µVision software  
---

## Algorithm(ASCENDING ORDER)
1. Initialize the register **R7** with count (number of elements).  
2. Get the first two elements into two registers.  
3. Compare the two elements:  
   - If the value in register **R0** is lower, exchange **A** and **R0** data.  
   - Otherwise, increment pointer and decrement register **R7**.  
4. Check if **R7 = 0** → if yes, move the register **R0 & A**.  
5. Increment pointer and decrement **R7**.  
6. If **R7 ≠ 0**, repeat from Step 2.  
7. Otherwise, stop the program.  
---

## Program (Ascending order)

<img width="952" height="1105" alt="image" src="https://github.com/user-attachments/assets/84d07188-0f56-428f-9265-157fe81a7913" />

## OUTPUT(Ascending order)

<img width="828" height="1580" alt="image" src="https://github.com/user-attachments/assets/5810bf91-6cf3-4911-8029-015262043776" />

<img width="876" height="399" alt="image" src="https://github.com/user-attachments/assets/554f8ab8-c089-4eb7-b7f7-8033fcb5f3d1" />


---

## Algorithm(Descending order)
1. Initialize the register **R7** with count.  
2. Get first two elements in two registers.  
3. Compare the two elements of data:  
   - If the value of **R0** register is high, then exchange **A** and **R0** data.  
   - Else, increment pointer and decrement register **R7**.  
4. Check if **R7 = 0**, then move the contents of **R0** and **A**.  
5. Again increment pointer and decrement **R7**.  
6. Check if **R7 = 0**:  
   - If **No**, repeat the process from Step 2.  
   - If **Yes**, stop the program.  
---
## Program (Descending order)
<img width="913" height="947" alt="image" src="https://github.com/user-attachments/assets/74bd6249-73f9-4022-bd65-3e88d77f641d" />

## OUTPUT(Descending order)
<img width="896" height="266" alt="image" src="https://github.com/user-attachments/assets/ecaabaa0-6ea6-4c61-a7a9-137874d762c4" />

<img width="816" height="1255" alt="image" src="https://github.com/user-attachments/assets/26862f84-497d-4426-af16-80a025f4d451" />


---
## RESULT:
Thus the sorting of given data was done using 8051 keil software.

