We removed the Secure Acceptance (SA) fields and keys from the old payment methods and added a new Unified Checkout payment method in the admin panel.

---

## 1. Added a New Payment Method

Added a new payment method:

- `Spree::Gateway::LdcCyberSourceUc` with display Front End

<img width="1033" height="170" alt="Screenshot from 2026-05-14 17-52-33" src="https://github.com/user-attachments/assets/bb720298-5f92-4d2c-98bf-a6fcabcb330f" />

---

## 2. Removed Secure Acceptance Integration from `Spree::Gateway::LdcCyberSourceSec` and keep only P12 integration and update the display to Back End

### Before Update

<img width="521" height="521" alt="unnamed (2) (1)" src="https://github.com/user-attachments/assets/6614bea2-0782-42dd-9ed3-558e8c199a24" />

### After Update

<img width="1073" height="535" alt="Screenshot from 2026-05-14 18-40-37" src="https://github.com/user-attachments/assets/f511f4ac-f588-4524-94f7-af4773be13c4" />

---

## 3. Removed the Old Credit Card Payment Method from Checkout

### Before Update

<img width="512" height="276" alt="unnamed (3)" src="https://github.com/user-attachments/assets/5924e8a2-cf72-4d51-a739-29819e283aad" />

### After Update

<img width="1178" height="544" alt="Screenshot from 2026-05-14 18-07-02" src="https://github.com/user-attachments/assets/0416c57c-40f0-4c46-8651-a4f8f7350a0d" />