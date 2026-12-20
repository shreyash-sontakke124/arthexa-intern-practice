1. Write pseudocode for an ATM withdrawal: check the PIN, check the balance, allow only
amounts that are multiples of 100, give the money, show the new balance:
Start
enter ATM pin
    If correct pin then
        If want to check balance
        For checking balence check 
            Enter balance 
            If want slip enter slip.
        
        If withdrawal amount check for balance amount 
            If enter the amount in the muptiplication of 100
                display invalid amount.
                re-enter the amount.  
            If balance is greater than 100
                Enter the amount in mupltiplication of 100.
                Then withdraw amount.
                enter ATM pin if same then 
                Give the money.
                If money is given then
                    Subtract given money from the balance and update balance. 
                    Then gives balance slip.
                Else exit
        Else 
            invaild pin and exit
            Display invalid balance for withdrawal.
    Else pin is not correct then 
        Display incorrect pin/invalid pin.
        Re-enter pin/ exit.
End.

2. Dry run it for three people: (a) correct PIN and enough money, (b) wrong PIN, (c) correct
PIN but balance too low:

(a) Person A has enter correct pin check balance having balance more than 10,000. withdraw 3,000 then gets slips of updated balance.
(b) Person B has enter wrong pin. so, B does not enter in the system even if he has balance.
(c) Person C has enter correct pin. Enters in the system. checks the balance. for withdrawal it is not multiplication of 100 then then system display low balance for withdrawal. 

3. Write pseudocode to find the second largest number in a list. Dry run it with [7, 3, 9, 5].

Start
Read the given list [7,3,9,5]
change the order as increasing order as 
If the number is grater than next number then switch the number position. 
[7,3,9,5] to [3,7,9,5] 
[3,7,9,5] to [3,7,9,5] 
[3,7,9,5] to [3,7,5,9] 
[3,7,5,9] to [3,5,7,9]
[3,5,7,9] new list
after getting new list take the last second number as second higest number in the list.
higest second number is 2. 

4. Which of your steps used sequence, which used selection, which used iteration? Mark
them.               
sequence: executing task`s one after another. I have used in taking inputs and displaying outputs.

selection: making desigion as using if/else statement, I have used in decision of pin checking, checks of withdrawal amount.  

iteration: If the enter pin is wrong then re-enter the pin.
