# Food delivery app, with an admin panel

A Flutter food ordering app on Firebase: a customer side with categories, cart and orders, and an admin side that manages the whole catalogue from inside the same app.

| Home | Cart |
|---|---|
| ![](images/finalApp/Screenshot_1769246602.png) | ![](images/finalApp/Screenshot_1769246581.png) |

## Features

- **Onboarding and auth.** Three intro pages, then sign in or sign up with email, or with a Google account.
- **Catalogue.** Food grouped by category (burger, pizza, salad, ice cream), each item with a name, price, image and short description.
- **Cart and orders.** Add to cart, change quantity, remove items, see the total, place the order, and follow it on the orders screen.
- **Wallet.** A balance per user, read from the user's document in Firestore.
- **Admin panel.** A separate area for an admin account that adds new items, edits and deletes existing ones, and manages categories. Product images are picked from the gallery and uploaded to Firebase Storage.
- **Arabic interface** with RTL layout throughout.

One Firestore database serves both sides, so anything the admin changes shows up in the customer app straight away.

## How it is built

```
lib/
├── main.dart
├── screens/
│   ├── introPages/       # onboarding
│   ├── singup.dart, signin.dart, ver.dart
│   ├── home.dart, navButton.dart
│   ├── item.dart, orderPage.dart, order.dart
│   ├── wallet.dart, profile.dart
│   └── admin.dart, adminhome.dart, addfood.dart
└── widgets/              # one widget per category, plus the shared list widgets
```

Firestore collections: `all-items`, `burger`, `pizza`, `salad`, `ice-cream`, `users`, `onOrder`.

## Stack

- Flutter and Dart
- Firebase Auth (email and Google sign in), Cloud Firestore, Firebase Storage
- `image_picker` for product photos
- `curved_navigation_bar`, `awesome_dialog`, `flutter_screenutil`

## Running it

```bash
git clone https://github.com/alaazoom/food-app.git
cd food-app
flutter pub get
flutter run
```

The Firebase configuration files are included so the app builds as published. If you fork it, create your own Firebase project, replace `google-services.json` and `GoogleService-Info.plist`, and run `flutterfire configure`.

## Contact

- Email: azooma912@gmail.com
- LinkedIn: [alaa-azoom-062b43400](https://www.linkedin.com/in/alaa-azoom-062b43400)
