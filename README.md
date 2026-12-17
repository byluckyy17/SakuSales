# SakuSales

**Fast sales and order recording for small food businesses.**

![Flutter](https://img.shields.io/badge/Flutter-1D4ED8?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-2563EB?style=for-the-badge&logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3B82F6?style=for-the-badge&logo=supabase&logoColor=white)
![OneSignal](https://img.shields.io/badge/OneSignal-1E3A8A?style=for-the-badge&logo=onesignal&logoColor=white)

<p align="center">
  <img src="assets/preview.png" alt="SakuSales preview" width="280" />
</p>

## ✨ Key Features

- **Seller dashboard** for orders, sales, and quick status updates
- **Product catalog** with sizes, glazes, and toppings
- **Pre-order sessions** with a public buyer page
- **Realtime orders** powered by Supabase Realtime
- **Push notifications** for new orders via OneSignal and an Edge Function
- **Recipe and ingredient tracking** to keep stock in check

## 🛠 Tech Stack

- **App:** Flutter, Dart, Riverpod
- **Backend:** Supabase (Auth, PostgreSQL, Realtime, RPC)
- **Notifications:** OneSignal
- **Buyer page:** static HTML and JavaScript

## 🚀 Getting Started

**Prerequisites:** Flutter SDK (stable), a Supabase project, and optionally a OneSignal app for push notifications.

```bash
git clone https://github.com/byluckyy17/SakuSales.git
cd SakuSales
```

1. Run `supabase/schema.sql` in the Supabase SQL Editor.
2. Create a seller account in Supabase Authentication.
3. Point the app to your Supabase project in `lib/core/constants/app_config.dart`.
4. Install dependencies and run the app:

```bash
flutter pub get
flutter run
```

For the full deployment steps, see [SETUP_GUIDE.md](SETUP_GUIDE.md).

## 🔗 Links

- **Repository:** [github.com/byluckyy17/SakuSales](https://github.com/byluckyy17/SakuSales)
- **Related projects:** [Patungin](https://github.com/byluckyy17/Patungin) · [Fintrack](https://github.com/byluckyy17/Fintrack) · [Cemiloo](https://github.com/byluckyy17/Cemiloo)
