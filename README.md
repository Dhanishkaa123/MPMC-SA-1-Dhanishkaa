EVEN AND ODD NUMBERS COUNTING USING 8051

Aim

Write an assembly language program in 8051 to count the number of even and odd numbers in an array of 10 elements and display the counts.

Apparatus Required

Personal Computer
Keil µVision software

Algorithm

1. Start the program.
2. Store 10 numbers in memory locations 30H to 39H.
3. Initialize RO = 3OH (starting address of array).
4. Initialize R * 1 = OAH (number of elements = 10).
5. Clear R2 (even count = 0).
6. Clear R3 (odd count = 0).
7. Load the current number into A using MOV A, @RO.
8. Perform ANL A, #01H to check the least significant bit.
9. If the result is 0, increment R2 (even count).
10. If the result is 1, increment R3 (odd count).
11. Increment RO to point to the next number.
12. Decrement R1 and repeat steps 7-11 until R * 1 = 0 .
13. Store the final even count (R2) in memory location 40H.
14. Store the final odd count (R3) in memory location 41H.
15. Stop the program.

Program :

     ORG 0000H
     LJMP START        
        ORG 0030H
    START:  MOV R0, #30H      
        MOV R1, #0AH      
        CLR A
        MOV R2, #00H     
        MOV R3, #00H   

    LOOP:   MOV A, @R0        
        ANL A, #01H       
        JZ IS_EVEN
        INC R3          
        SJMP NEXT
    IS_EVEN:
        INC R2         

    NEXT:   INC R0            
        DJNZ R1, LOOP
        MOV 40H, R2   
        MOV 41H, R3    
    HALT:   SJMP HALT      

     END

OUTPUT:

<img width="1600" height="712" alt="image" src="https://github.com/user-attachments/assets/b97f3157-a873-464a-8fca-a3f5ee1b86a9" />



RESULT:
Thus the program is written to count the number of even and odd numbers in an array of 10 elements and display the counts.
