# ATM System 🏧💳

A fully functional command-line ATM (Automated Teller Machine) simulation built with Python. Manage your virtual bank account with secure PIN authentication!

## 🎯 Features

- **🔐 Secure PIN System**
  - Set 4-digit PIN for account security
  - PIN confirmation during setup
  - PIN validation for all transactions
  
- **💰 Banking Operations**
  - Check account balance
  - Deposit money
  - Withdraw funds
  - Insufficient funds protection
  
- **🛡️ Security Features**
  - PIN authentication required for all operations
  - One-time PIN setup
  - Protected transactions
  
- **🔄 User-Friendly Interface**
  - Menu-driven system
  - Continue/exit options
  - Clear transaction feedback

<div align="center">

### Don't want to clone? No problem! Run it instantly:

[![Open in Codespaces](https://img.shields.io/badge/Open%20in-Codespaces-green?style=for-the-badge&logo=github)](https://codespaces.new/sridharchinthaparthi/atm-system)

**Perfect for:**
- 📱 Mobile browsing - Test from your phone!
- ⚡ Quick exploration - No setup required
- 🧪 Experimentation - Fork and modify

</div>

## 📋 Prerequisites

- Python 3.10 installed on your system

## 🔧 Installation

1. Clone the repository:
```bash
git clone https://github.com/sridahrchinthaparthi/atm-system.git
```

2. Navigate to the project directory:
```bash
cd atm-system
```

3. Run the ATM system:
```bash
python atm.py
```

## 🎮 How to Use

### First Time Setup
1. **Set your PIN** (Option 4)
   - Enter a 4-digit PIN
   - Confirm your PIN
   - PIN is now set for all future transactions

### Available Operations

```
1. Deposit    - Add money to your account
2. Withdraw   - Take money from your account
3. Check Balance - View current balance
4. Set Pin    - Set your 4-digit security PIN
5. Exit       - Close the ATM session
```

### Transaction Flow
1. Select an operation from the menu
2. Enter your 4-digit PIN for authentication
3. Complete the transaction
4. Choose to continue or exit

## 📸 Example Usage

```
------------------------------------------------------------
-----WELCOME TO THIS ATM------
Enter 1: Deposit
Enter 2: Withdraw
Enter 3: Check Balance
Enter 4: Set Pin
Enter 5: Exit
Enter your choice: 4
------------------------------------------------------------
Enter a 4 Digit Pin: 1234
Confirm your Pin: 1234
Pin set successful

Do you want to continue (y/n)? : y
------------------------------------------------------------
-----WELCOME TO THIS ATM------
Enter 1: Deposit
Enter 2: Withdraw
Enter 3: Check Balance
Enter 4: Set Pin
Enter 5: Exit
Enter your choice: 1
Enter a 4 Digit Pin: 1234
Enter your amount to Deposit: 5000
Amount of 5000 Rs. Deposited Successfully

Do you want to continue (y/n)? : y
------------------------------------------------------------
Enter your choice: 3
Enter a 4 Digit Pin: 1234
Available Balance in your A/C is: 5000 Rs.
```

## 💻 Code Structure

```python
# Global Variables
bal = 0        # Account balance
og_pin = None  # User's PIN

# Core Functions
def set_pin():
    """Set 4-digit PIN with confirmation"""
    
def check_bal():
    """Display current account balance"""
    
def deposit():
    """Add money to account"""
    
def withdraw():
    """Remove money from account (with balance check)"""
    
def services():
    """Main ATM menu and operation handler"""
```

## 🔒 Security Features

### PIN Authentication
- All transactions require PIN verification
- PIN must be set before performing operations
- PIN confirmation during setup prevents typos

### Transaction Validation
- ✅ Deposit: Adds amount to balance
- ✅ Withdraw: Checks sufficient funds before withdrawal
- ✅ Balance Check: Displays current balance
- ❌ Invalid PIN: Denies access to operations

## 🎯 Features Breakdown

| Feature | Description | Security |
|---------|-------------|----------|
| Set PIN | One-time 4-digit PIN setup | ✅ Confirmation required |
| Deposit | Add funds to account | 🔐 PIN protected |
| Withdraw | Remove funds from account | 🔐 PIN + Balance check |
| Check Balance | View current balance | 🔐 PIN protected |
| Exit | Close ATM session | ✅ Anytime |

## 🛠️ Future Enhancements

- [ ] Add transaction history tracking
- [ ] Implement multiple user accounts
- [ ] Add PIN change functionality
- [ ] Include transaction receipts
- [ ] Add daily withdrawal limits
- [ ] Implement account lockout after failed attempts
- [ ] Add mini-statement feature
- [ ] Create GUI version using Tkinter
- [ ] Add database integration for persistence
- [ ] Include fund transfer between accounts
- [ ] Add interest calculation feature
- [ ] Implement different account types (Savings, Current)
- [ ] Add biometric authentication simulation
- [ ] Include denomination selection for withdrawals

## ⚠️ Important Notes

- This is a **simulation** for educational purposes
- Account data is stored in memory (resets on restart)
- PIN is stored as plain integer (not encrypted)
- For real applications, use proper encryption and database storage

## 🧪 Testing Scenarios

### Test Case 1: First Time User
1. Try checking balance without PIN → Error
2. Set PIN (1234)
3. Check balance → 0 Rs.

### Test Case 2: Deposit & Withdraw
1. Deposit 10000 Rs.
2. Check balance → 10000 Rs.
3. Withdraw 3000 Rs.
4. Check balance → 7000 Rs.

### Test Case 3: Insufficient Funds
1. Balance: 1000 Rs.
2. Try withdrawing 2000 Rs.
3. Should show "Insufficient Funds"

### Test Case 4: Wrong PIN
1. Enter wrong PIN
2. Should deny access to operation

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/sridahrchinthaparthi/atm-system/issues).

### Ways to Contribute:
- Add encryption for PIN storage
- Implement transaction logging
- Create GUI interface
- Add database integration
- Improve error handling
- Add input validation

### Steps to Contribute:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Contact

**Sridhar Chinthaparthi**
- Email: sridhar.chinthaparthi@gmail.com
- GitHub: [@sridharchinthaparthi](https://github.com/sridharchinthaparthi)

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

## ⭐ Show your support

Give a ⭐️ if this project helped you learn about ATM systems!

---


**💳 Banking Made Simple! 🏧**
