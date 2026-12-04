# CIMB Savings Accounts – Decorator Pattern

## Problem Statement
CIMB is a digital bank that offers GSave and UpSave savings accounts. As with a typical Savings Account, it contains accountNumber, accountName, and a balance for that account.

The typical savings account offers an interest rate of 1%.
The benefits of the typical savings account is the same with the "Standard Savings Account" as compared to other banks.

The GSave account offers an interest rate of 2.5%.
Benefits include the "Standard Savings Account" plus access to "GCash transfer".

The UpSave account offers the highest interest rate of 4.0%.
Benefits include the "Standard Savings Account" plus "with Insurance".

Develop a decorator pattern approach that will implement the given UML diagram.

Methods:
1. showAccountType() - Returns "Savings Account", "GSave" or "UpSave"
2. getInterestRate() - 1% for Savings Account; 2.5% for GSave; 4.0% for UpSave
3. getBalance() - Returns the balance of the account set.
4. showBenefits() - "Standard Savings Account" for Savings Account; benefits offered by savings account + "GCash Transfer"; benefits offered by savings account + "With Insurance"
5. computeBalanceWithInterest() - Returns the balance plus the interest depending on the interest rate.
6. showInfo() - Returns details of account number, account name, and balance.

BankAccountDecorator must be an interface. No extra methods other than those in the diagram (setters and getters allowed).

## UML Class Diagram
```mermaid
classDiagram
    class BankAccount {
        <<interface>>
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }
    class BankAccountDecorator {
        <<interface>>
        +setBankAccount(BankAccount) void
    }
    class SavingsAccount {
        -accountNumber String
        -accountName String
        -balance Double
    }
    class GSave {
        -bankAccount BankAccount
    }
    class UpSave {
        -bankAccount BankAccount
    }
    class Cimb {
        +main(String[]) void
    }
    BankAccount <|.. SavingsAccount
    BankAccount <|-- BankAccountDecorator
    BankAccountDecorator <|.. GSave
    BankAccountDecorator <|.. UpSave
    BankAccountDecorator o-- BankAccount
    Cimb ..> BankAccount
```
