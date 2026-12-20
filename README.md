[![Ahmed Sherif, .NET backend developer. Open my interactive portfolio.](./assets/expedition.jpg)](https://ahmedsh505.github.io/)

**[Explore my work](https://ahmedsh505.github.io/#work)** · [Backend résumé (PDF)](https://ahmedsh505.github.io/assets/Ahmed-Sherif-backend.pdf) · [LinkedIn](https://www.linkedin.com/in/a7med-sherif) · [Email me](mailto:AhmedSherifNaseem@gmail.com)

I’m Ahmed, a **.NET backend developer** in Cairo, Egypt. I design and build software systems with **C#, ASP.NET Core and SQL Server**. I’m open to backend roles and freelance projects.

*What happens if the server saves a change but the reply never reaches the user?* For [Yathrib](https://yathrib.net/en), that meant making checkout safe to retry. For Taqwa, it meant deciding what a phone should sync after midnight.

<img src="./assets/icons/briefcase-business.svg" width="15" height="15" alt=""> &nbsp; My current client sells laptops online and over the counter. I’m building a system to keep track of stock and orders across both sales channels.

<img src="./assets/icons/graduation-cap.svg" width="15" height="15" alt=""> &nbsp; I graduated from **Zagazig University** in 2026 with a B.Sc. in Computer Science. I also trained through the Digital Egypt Pioneers Initiative (DEPI).

<img src="./assets/icons/messages-square.svg" width="15" height="15" alt=""> &nbsp; If you’re exploring my code, [Entertainia’s refund service](https://github.com/Ahmedsh505/Entertainia/blob/main/Service/Services/RefundService.cs) is a good place to start.

## <img src="./assets/icons/rocket.svg" width="20" height="20" alt=""> Featured Projects

### <img src="./assets/icons/shopping-bag.svg" width="17" height="17" alt=""> Yathrib Perfumes <a href="https://ahmedsh505.github.io/work/yathrib.html"><img align="right" width="28%" alt="Read about the catalog and checkout APIs" src="./assets/projects/yathrib.webp?v=8c5ae20"></a>

**Freelance** · [Live&nbsp;store](https://yathrib.net/en) · [Try&nbsp;checkout](https://ahmedsh505.github.io/work/yathrib.html#demo)

- I built the catalog and checkout APIs for Yathrib’s bilingual store with **ASP.NET Core 10** and **EF Core**.
- Each order records the bottle size and price at checkout, so a later price change won’t affect an earlier purchase.
- If a shopper’s connection drops during checkout, a retry with the same **idempotency key** returns the original order without creating a duplicate.

### <img src="./assets/icons/ticket.svg" width="17" height="17" alt=""> Entertainia <a href="https://ahmedsh505.github.io/work/entertainia.html"><img align="right" width="28%" alt="Explore ticket bookings and refunds" src="./assets/projects/tickets.webp?v=8c5ae20"></a>

**DEPI capstone** · [Try&nbsp;a&nbsp;refund](https://ahmedsh505.github.io/work/entertainia.html#demo) · [Demo](https://entertainia.runasp.net/) · [Code](https://github.com/Ahmedsh505/Entertainia)

- I integrated **Paymob** [checkout](https://github.com/Ahmedsh505/Entertainia/blob/main/Service/Services/PaymentService.cs) and [refunds](https://github.com/Ahmedsh505/Entertainia/blob/main/Service/Services/RefundService.cs) for event bookings.
- The payment service verifies Paymob’s signature before updating an order. For refunds, I added checks for incomplete payments and duplicate requests.
- I set up booking confirmations through **SendGrid** and helped build the forms with **Razor** and JavaScript.

### <img src="./assets/icons/car-front.svg" width="17" height="17" alt=""> Smart Parking <a href="https://ahmedsh505.github.io/work/smart-parking.html"><img align="right" width="28%" alt="See the Smart Parking gate test" src="./assets/projects/parking.webp?v=8c5ae20"></a>

**Graduation project** · [Try&nbsp;the&nbsp;gate&nbsp;test](https://ahmedsh505.github.io/work/smart-parking.html#demo)

- I built the **.NET 10** backend that tracks vehicle entry, exit and parking occupancy.
- I integrated **seven ONNX models** for vehicle, license plate and face recognition.
- In a staged gate test, a different driver took the car to the exit. The guard received a live **SignalR** alert.

### <img src="./assets/icons/laptop.svg" width="17" height="17" alt=""> Laptop Inventory <a href="https://ahmedsh505.github.io/work/retail.html"><img align="right" width="28%" alt="Read about tracking stock by serial number" src="./assets/projects/retail.webp?v=8c5ae20"></a>

**In development** · [Try&nbsp;order&nbsp;approval](https://ahmedsh505.github.io/work/retail.html#demo)

- The shop sells new, used and refurbished laptops. I designed the database to record each unit’s condition and purchase cost under its serial number.
- At checkout, the API validates the customer’s coupon. Staff review and approve the order before dispatch.

### <img src="./assets/icons/book-open.svg" width="17" height="17" alt=""> Daftar <a href="https://ahmedsh505.github.io/work/daftar.html"><img align="right" width="28%" alt="Explore the Daftar school register" src="./assets/projects/daftar.jpg"></a>

**In testing** · [Publish&nbsp;a&nbsp;grade](https://ahmedsh505.github.io/work/daftar.html#demo)

- I built a bilingual school register with **PostgreSQL** and **Supabase Auth**. Each family sees only their child’s published results.
- I tested the teacher and parent views with two sample families, including sign-in and PDF reports. Private notes stay out of family reports by default.

### <img src="./assets/icons/moon.svg" width="17" height="17" alt=""> Taqwa <a href="https://ahmedsh505.github.io/work/taqwa.html"><img align="right" width="28%" alt="Explore Taqwa’s offline sync" src="./assets/projects/taqwa.jpg"></a>

**Web and Android** · [Try&nbsp;offline&nbsp;sync](https://ahmedsh505.github.io/work/taqwa.html#demo)

- I built an Arabic worship tracker that shares prayer and date logic across web and Android.
- The **offline queue** keeps dated notes after midnight in Cairo. A late sync can’t mark the next day’s prayers as complete.

## <img src="./assets/icons/file-badge.svg" width="20" height="20" alt=""> Training and Certifications

- [**Full Stack .NET Web Developer**](https://drive.google.com/file/d/1UJKKs96tgr1ZRLPjG6AUrOEey_vLC2aL/view?usp=sharing) — Digital Egypt Pioneers Initiative (DEPI), MCIT · Dec 2025
- [**Business English Track**](https://drive.google.com/file/d/1F32b_dO_fSvXFpJnDwNIWQH1iZMZMAUe/view?usp=sharing) — Berlitz Egypt, DEPI · Dec 2025
- **Git & GitHub** — Almdrasa · Aug 2025
- **Advanced SQL** — HackerRank · Jul 2025

## <img src="./assets/icons/handshake.svg" width="20" height="20" alt=""> Connect with Me

If you’d like to discuss a project or ask about my work, I’d be glad to hear from you.

[Backend résumé (PDF)](https://ahmedsh505.github.io/assets/Ahmed-Sherif-backend.pdf) · [Full-stack&nbsp;résumé&nbsp;(PDF)](https://ahmedsh505.github.io/assets/Ahmed-Sherif-full-stack.pdf)

<a href="https://ahmedsh505.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-243459?style=for-the-badge"></a> <a href="https://www.linkedin.com/in/a7med-sherif"><img alt="Ahmed Sherif on LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a> <a href="mailto:AhmedSherifNaseem@gmail.com"><img alt="Email Ahmed Sherif" src="https://img.shields.io/badge/Email%20me-BC3446?style=for-the-badge&logo=gmail&logoColor=white"></a> <a href="https://www.instagram.com/7mada_505"><img alt="Instagram @7mada_505" src="https://img.shields.io/badge/7mada__505-AB2E6F?style=for-the-badge&logo=instagram&logoColor=white"></a>

## <img src="./assets/icons/wrench.svg" width="20" height="20" alt=""> Tech Stack

**Backend**

![C#](https://img.shields.io/badge/-C%23-05122A?style=flat) ![.NET](https://img.shields.io/badge/-.NET-05122A?style=flat&logo=dotnet&logoColor=B69BFF) ![ASP.NET Core](https://img.shields.io/badge/-ASP.NET%20Core-05122A?style=flat&logo=dotnet&logoColor=B69BFF) ![REST APIs](https://img.shields.io/badge/-REST%20APIs-05122A?style=flat) ![MVC](https://img.shields.io/badge/-MVC-05122A?style=flat) ![SignalR](https://img.shields.io/badge/-SignalR-05122A?style=flat) ![Identity](https://img.shields.io/badge/-Identity-05122A?style=flat) ![JWT](https://img.shields.io/badge/-JWT-05122A?style=flat&logo=jsonwebtokens&logoColor=FFFFFF)

**Databases & data access**

![SQL Server](https://img.shields.io/badge/-SQL%20Server-05122A?style=flat) ![T-SQL](https://img.shields.io/badge/-T--SQL-05122A?style=flat) ![Entity Framework Core](https://img.shields.io/badge/-Entity%20Framework%20Core-05122A?style=flat&logo=dotnet&logoColor=B69BFF) ![LINQ](https://img.shields.io/badge/-LINQ-05122A?style=flat) ![EF Core Migrations](https://img.shields.io/badge/-EF%20Core%20Migrations-05122A?style=flat) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-05122A?style=flat&logo=postgresql&logoColor=87C6FF)

**Testing & integrations**

![xUnit](https://img.shields.io/badge/-xUnit-05122A?style=flat) ![Swagger](https://img.shields.io/badge/-Swagger-05122A?style=flat&logo=swagger&logoColor=85EA2D) ![Paymob](https://img.shields.io/badge/-Paymob-05122A?style=flat) ![SendGrid](https://img.shields.io/badge/-SendGrid-05122A?style=flat) ![ONNX Runtime](https://img.shields.io/badge/-ONNX%20Runtime-05122A?style=flat)

**Other languages and web technologies**

![Razor](https://img.shields.io/badge/-Razor-05122A?style=flat) ![HTML](https://img.shields.io/badge/-HTML-05122A?style=flat&logo=html5&logoColor=FF7140) ![CSS](https://img.shields.io/badge/-CSS-05122A?style=flat&logo=css&logoColor=80B7FF) ![JavaScript](https://img.shields.io/badge/-JavaScript-05122A?style=flat&logo=javascript&logoColor=F7DF1E) ![C++](https://img.shields.io/badge/-C%2B%2B-05122A?style=flat&logo=cplusplus&logoColor=87C6FF)

I use AI assistance to build interfaces with React, Next.js, React Native and TypeScript.

**Tools**

![Git](https://img.shields.io/badge/-Git-05122A?style=flat&logo=git&logoColor=F05032) ![GitHub](https://img.shields.io/badge/-GitHub-05122A?style=flat&logo=github&logoColor=FFFFFF) ![Visual Studio](https://img.shields.io/badge/-Visual%20Studio-05122A?style=flat)
