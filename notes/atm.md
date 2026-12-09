
# **Python Practical Lab: ATM Application**

**Transflower TAP – Python Fundamentals | Functions | Conditional Statements | Loops**

Let's build a simple ATM application using Python. We will divide the application into small functions, where each function performs a specific banking operation.

## **1. Application design**

```
              ATM APPLICATION
                    |
              insertCard()
                    |
               verifyPIN()
                    |
             Display Main Menu
                    |
        +-----------+-----------+
        |           |           |
   Check Balance  Withdraw    Deposit
        |           |           |
 checkBalance() withdrawMoney() depositMoney()
        |           |           |
        +-----------+-----------+
                    |
              printReceipt()
                    |
               Eject Card
```

## **2. Python program – atm.py**

Create a file named `atm.py` and write the following code.


## **3. Execute the application**

Open VS Code terminal:

```
python atm.py
```

Sample execution:

```
================================
       WELCOME TO TRANSFLOWER ATM
================================

Please insert your card: 1234567890
Card accepted successfully!

Enter your 4-digit PIN: 1234
PIN verified successfully!

========== ATM MENU ==========
1. Check Balance
2. Withdraw Money
3. Deposit Money
4. Print Receipt
5. Exit

Enter your choice: 1

---------- ACCOUNT BALANCE ----------
Available Balance: Rs. 10000.0
```

## **4. Understand the object-oriented design opportunity**

Initially, we developed this application using functions and a dictionary.

Now ask students:

**What happens when we want to support 1000 bank customers?**

We need to maintain multiple accounts, cards, PINs and balances.

We can evolve our design into Object-Oriented Programming.

```
                 ATM
                  |
          +-------+-------+
          |               |
       Account          Card
          |               |
    accountNumber      cardNumber
    accountHolder      PIN
    balance
          |
    +-----+------+
    |            |
  Savings      Current
  Account      Account
```

## **5. TAP student assignments**

| Level        | Assignment                             |
| ------------ | -------------------------------------- |
| Beginner     | Add PIN validation with three attempts |
| Beginner     | Prevent negative deposits              |
| Intermediate | Maintain transaction history           |
| Intermediate | Support multiple bank accounts         |
| Advanced     | Implement Account and ATM classes      |
| Advanced     | Store account details in MySQL         |
| Project      | Build ATM REST API using FastAPI       |

## **6. Mentor's discussion questions**

1. Why did we create separate functions for each ATM operation?
2. What is the responsibility of `verifyPIN()`?
3. Why are we using a dictionary to store account information?
4. What happens if a customer enters an invalid withdrawal amount?
5. How would you prevent two simultaneous withdrawals from overdrawing an account?
6. How would you replace in-memory data with a database?

**Mentor's takeaway:**

An ATM is not just a collection of buttons. It is a business application.

Every button represents a business operation. Every operation has rules. Every rule must be implemented, tested and protected.

This is how we move from learning Python syntax to thinking like software engineers.

*Note: This is an educational simulation. A real banking ATM requires secure PIN handling, encrypted communication, transaction authorization, audit logs and reliable banking infrastructure.*