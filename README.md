# CIMB Savings Accounts – Decorator Pattern

CIMB is a digital bank that offers GSave and UpSave savings accounts. As with a typical Savings Account, it contains accountNumber, accountName, and a balance for that account.

The typical savings account offers an interest rate of 1%.
The benefits of the typical savings account is the same with the "Standard Savings Account" as compared to other banks.

The GSave account offers an interest rate of 2.5%.
Benefits include the "Standard Savings Account" plus access to "GCash transfer".

The UpSave account offers the highest interest rate of 4.0%.
Benefits include the "Standard Savings Account" plus "with Insurance".

Methods:
1. showAccountType() - Returns "Savings Account", "GSave" or "UpSave"
2. getInterestRate() - 1% for Savings Account; 2.5% for GSave; 4.0% for UpSave
3. getBalance() - Returns the balance of the account set.
4. showBenefits() - "Standard Savings Account" for Savings Account; benefits offered by savings account + "GCash Transfer"; benefits offered by savings account + "With Insurance"
5. computeBalanceWithInterest() - Returns the balance plus the interest depending on the interest rate.
6. showInfo() - Returns details of account number, account name, and balance.

# UML Diagram
<img width="727" height="707" alt="image" src="https://github.com/user-attachments/assets/3cf795c5-b20d-4cf2-959b-2a4825dd5da3" />

# Output
<img width="1105" height="716" alt="image" src="https://github.com/user-attachments/assets/62001d7d-2c74-4b69-9911-cc0747784e65" />
