We configured new unified checkout authorization and instead of redirect to another payment a sidebar payment form will open on same page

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

## 5. After adding details we submit form and we will redirect to confirm order page when authorization successful

<img width="1209" height="624" alt="Screenshot from 2026-05-26 23-08-34" src="https://github.com/user-attachments/assets/e93053fd-6432-4ee3-b1e2-a6c62d5e1ddd" />

## 6. After confirming order we redirect to order confirmation page

<img width="1209" height="624" alt="Screenshot from 2026-05-26 23-08-43" src="https://github.com/user-attachments/assets/fd447dc9-a652-4a87-ac82-f9ddfc60d018" />

Now Order is created successfully after authorization

<img width="1241" height="556" alt="Screenshot from 2026-05-26 23-13-47" src="https://github.com/user-attachments/assets/af955a24-59cc-4135-a4ad-0727608dd6a6" />

Transaction created on cybersource test account

<img width="1241" height="556" alt="Screenshot from 2026-05-26 23-16-03" src="https://github.com/user-attachments/assets/2d7a59ae-178c-4dda-a0db-b0e2fedac6c0" />