# 📇 Address Book Manager

<div align="center">

![Address Book](https://img.shields.io/badge/Address%20Book-Manager-blue?style=for-the-badge&logo=contacts&logoColor=white)
![C Language](https://img.shields.io/badge/C-Language-00599C?style=for-the-badge&logo=c&logoColor=white)
![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge&logo=github-actions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge&logo=open-source-initiative&logoColor=white)

*A sleek and efficient contact management system built in C*

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Contributing](#-contributing)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎯 Core Functionality
- **📝 Create Contacts** - Add new contacts with validation
- **🔍 Smart Search** - Find contacts by name or email
- **✏️ Edit Contacts** - Update existing contact information
- **🗑️ Delete Contacts** - Remove contacts safely
- **📋 List All** - View all contacts in organized format

</td>
<td width="50%">

### 🛡️ Data Management
- **💾 File Persistence** - Automatic CSV file storage
- **🔒 Input Validation** - Robust data validation
- **🚫 Duplicate Prevention** - No duplicate entries allowed
- **📱 Phone Validation** - 10-digit phone number format
- **📧 Email Validation** - Proper email format checking

</td>
</tr>
</table>

---

## 🚀 Quick Start

### 📋 Prerequisites

```bash
# Ensure you have GCC compiler installed
gcc --version
```

### 💻 Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd "Address Book Project"

# Build the project
make

# Run the application
./a.out
```

---

## 🎮 Usage

### 📱 Main Menu

```
┌─────────────────────────────────┐
│        Address Book Menu        │
├─────────────────────────────────┤
│  1. 📝 Create contact          │
│  2. 🔍 Search contact          │
│  3. ✏️  Edit contact            │
│  4. 🗑️  Delete contact          │
│  5. 📋 List all contacts       │
│  6. 🚪 Exit                    │
└─────────────────────────────────┘
```

### 🔧 Operations

| Operation | Description | Validation |
|-----------|-------------|------------|
| **Create** | Add new contact | ✅ Name (letters only), Phone (10 digits), Email (@, .com) |
| **Search** | Find by name/email | 🔍 Exact match search |
| **Edit** | Modify existing data | ✏️ Update name, phone, or email |
| **Delete** | Remove contact | 🗑️ Delete by name, phone, or email |
| **List** | Display all contacts | 📋 Formatted contact list |

---

## 📁 Project Structure

```
📦 Address Book Project
├── 📄 main.c           # Main application entry point
├── 📄 contact.c        # Core contact operations
├── 📄 contact.h        # Contact structure definitions
├── 📄 file.c           # File I/O operations
├── 📄 file.h           # File operation headers
├── 📄 populate.c       # Sample data (commented)
├── 📄 populate.h       # Population headers
├── 📄 makefile         # Build configuration
├── 📄 file.csv         # Contact data storage
└── 📄 README.md        # This file
```

---

## 🛠️ Technical Details

### 🏗️ Architecture

```mermaid
graph TD
    A[Main Menu] --> B[Contact Operations]
    B --> C[Create Contact]
    B --> D[Search Contact]
    B --> E[Edit Contact]
    B --> F[Delete Contact]
    B --> G[List Contacts]
    C --> H[File Storage]
    D --> H
    E --> H
    F --> H
    G --> H
```

### 📊 Data Structure

```c
typedef struct Contact {
    char name[50];     // Contact name
    char phone[20];    // Phone number
    char email[50];    // Email address
} Contact;

typedef struct {
    Contact contacts[MAX_CONTACTS];  // Array of contacts
    int contactCount;                // Current count
} AddressBook;
```

---

## 🎯 Key Features Showcase

<div align="center">

### 🔐 Input Validation
![Validation](https://img.shields.io/badge/Name-Letters%20Only-success?style=flat-square)
![Phone](https://img.shields.io/badge/Phone-10%20Digits-success?style=flat-square)
![Email](https://img.shields.io/badge/Email-Valid%20Format-success?style=flat-square)

### 🚫 Duplicate Prevention
![Unique Names](https://img.shields.io/badge/Names-Unique-orange?style=flat-square)
![Unique Phones](https://img.shields.io/badge/Phones-Unique-orange?style=flat-square)
![Unique Emails](https://img.shields.io/badge/Emails-Unique-orange?style=flat-square)

### 💾 Data Persistence
![CSV Storage](https://img.shields.io/badge/Storage-CSV%20Format-blue?style=flat-square)
![Auto Save](https://img.shields.io/badge/Save-Automatic-blue?style=flat-square)

</div>

---

## 🔧 Build Commands

```bash
# Compile all source files
make

# Clean build artifacts
make clean

# Manual compilation
gcc -o address_book *.c
```

---

## 📈 Future Enhancements

- [ ] 🌐 Web interface
- [ ] 📱 Mobile app version
- [ ] 🔄 Import/Export functionality
- [ ] 🔍 Advanced search filters
- [ ] 📊 Contact statistics
- [ ] 🎨 GUI implementation

---

## 🤝 Contributing

<div align="center">

[![Contributors Welcome](https://img.shields.io/badge/Contributors-Welcome-brightgreen?style=for-the-badge&logo=github)](CONTRIBUTING.md)

</div>

1. 🍴 Fork the repository
2. 🌿 Create feature branch (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit changes (`git commit -m 'Add AmazingFeature'`)
4. 📤 Push to branch (`git push origin feature/AmazingFeature`)
5. 🔄 Open Pull Request

---

## 📄 License

<div align="center">

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

</div>

---

<div align="center">

### 🌟 Show your support

Give a ⭐️ if this project helped you!

[![GitHub stars](https://img.shields.io/github/stars/yourusername/address-book?style=social)](https://github.com/yourusername/address-book)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/address-book?style=social)](https://github.com/yourusername/address-book)

---

**Made with ❤️ and C**

</div>