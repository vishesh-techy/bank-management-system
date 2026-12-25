# Bank Management System

My first programming project, from 2023. It's a small Python program that runs in the terminal, and it's what got me interested in programming.

You can create an account, deposit money, withdraw money and check the balance.

## Run it

You need Python 3. Nothing else to install.

```bash
python main.py
```

## What it looks like

```text
****** Bank Management System ******

1. Create Account
2. Deposit Money
3. Withdraw Money
4. Check Balance
5. Exit

Enter your Choice (1 to 5): 1
Enter Account Number : 123456789
Enter Account Holder's Name : vishesh
Enter Initial Balance : 20000
Account created successfully

Enter your Choice (1 to 5): 2
Enter Account Number : 123456789
Enter Amount to Deposit : 500
Deposited 500.0 successfully. New balance : 20500.0
```

## Good to know

- Accounts are kept in memory, so they're gone when you close the program.
- Typing letters where it asks for an amount will crash it.
- I've left it simple on purpose. The code was copied back from my 2023 project report. The part that was missing (withdraw, check balance and the menu) was rewritten with Claude's help.

MIT license.
