# GoDrive — Car Rental System

A Java Swing desktop application for a car rental management system, developed as a university degree project.

---

## Features

- **User Authentication** — Register and login with email and password
- **Car Selection** — Browse available cars across three categories with pricing
- **Date & Time Booking** — Select rental start/end dates and times with validation
- **Location Pickup** — Choose from multiple pickup locations (Tapah, Kuantan, Kuching)
- **Add-Ons** — Optional insurance and roadside assistance packages
- **Payment** — Supports Online Banking (Maybank, CIMB, Public Bank) and E-Wallet (TNG, DuitNow, Boost)
- **Promo Code** — Apply discount with code `DRIVEWITHUS`
- **Receipt** — On-screen receipt with full booking breakdown

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17+ |
| GUI | Java Swing (NetBeans GroupLayout) |
| Build | Apache Ant (`build.xml`) |
| IDE | NetBeans |
| Dependencies | `datechooser.jar`, `swing-time-picker.jar`, `TimingFramework-0.55.jar`, `AbsoluteLayout.jar` |

---

## Project Structure

```
DynamicPanel/
├── src/
│   └── Main/               # All application screens
│       ├── Login.java
│       ├── SignUp.java
│       ├── DateTime.java
│       ├── Location.java
│       ├── Cars1/2/3.java
│       ├── AddsOn.java
│       ├── Payment.java
│       ├── PaymentMethod.java
│       ├── onlineBanking.java
│       ├── ewalletBanking.java
│       └── Receipt.java
├── data/
│   ├── Register.txt            # User accounts (email,password)
│   ├── OnlineBankingInfo.txt   # Sample banking credentials
│   └── eWalletBankingInfo.txt  # Sample e-wallet credentials
├── images/
│   ├── Bank/                   # Bank logo images
│   ├── Cars/                   # Car images
│   └── MultiPanel/             # UI panel images
├── libs/                       # Dependency JARs
└── nbproject/                  # NetBeans project config
```

---

## Getting Started

### Prerequisites

- Java JDK 17 or later
- NetBeans IDE (recommended) **or** Apache Ant

### Run in NetBeans

1. Clone the repository
2. Open NetBeans → **File → Open Project** → select the `DynamicPanel` folder
3. Click **Run Project (F6)**

### Run with Ant

```bash
ant run
```

---

## Sample Login Credentials

| Type | Field | Value |
|---|---|---|
| App Login | Email | `demo@godrive.com` |
| App Login | Password | `demo123` |
| Online Banking (Maybank) | Card No. | `1234567890` |
| Online Banking (Maybank) | Username | `user1` |
| Online Banking (Maybank) | Password | `pass123` |
| E-Wallet (TNG) | Username | `user1` |
| E-Wallet (TNG) | Password | `pass123` |

Full sample data is in `data/OnlineBankingInfo.txt` and `data/eWalletBankingInfo.txt`.

**Promo code:** `DRIVEWITHUS` (RM10 off)

---

## Known Limitations

- Passwords are stored in plaintext (acceptable for academic demo purposes)
- No database — all data is stored in `.txt` files
- Images must remain in the `images/` folder relative to the working directory

---

## Developer

Developed by **nvshirfn** as a Computer Science degree project.
