We implemented the new Unified Checkout form and removed the old payment form.
---

## 1. Update New method `Spree::Gateway::LdcCyberSourceUc` to active and add unified keys from cybersource in respective input fields

- Api Key
- Api Secret

<img width="616" height="531" alt="Screenshot from 2026-05-26 20-34-16" src="https://github.com/user-attachments/assets/f12ea479-c449-4187-92b3-7ea634d2b5b2" />

## 2. We added the new credit card option. When toggle on credit card below you will see `checkout with Card` button having payment methods logo below

<img width="1027" height="588" alt="Screenshot from 2026-05-26 20-42-04" src="https://github.com/user-attachments/assets/f1e64eb5-0c9a-494d-b051-c234315aa68f" />

## 3. After click on `checkout with Card` button a checkout sideform will show instead of redirect user to payment page like before

<img width="1027" height="588" alt="Screenshot from 2026-05-26 20-46-30" src="https://github.com/user-attachments/assets/0a6d768d-f1fc-4120-8450-bcfba6a46dca" />

## 4. Now we will fill card details

<img width="589" height="628" alt="Screenshot from 2026-05-26 23-07-47" src="https://github.com/user-attachments/assets/438499cf-75c3-458b-aa4c-aca198b0d618" />

## 5. Unified checkout add an additional billing details section. We will handle this in the next phase. 
<img width="533" height="590" alt="Screenshot from 2026-05-27 00-00-08" src="https://github.com/user-attachments/assets/0d785be4-99bc-44b7-8b70-73d43b13fe84" />
 

