# Expense Manager

A Flutter application for managing income and expenses with a clean, modern UI.

## Features

- **Transaction Management**: Add, edit, and delete income and expense transactions
- **Balance Tracking**: View total balance, income, and expenses at a glance
- **Categories**: Organize transactions with customizable categories
- **Date Filtering**: Filter transactions by date range
- **Transaction History**: View all transactions in a detailed list
- **Local Storage**: All data is stored locally using SharedPreferences

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK
- An IDE (Android Studio, VS Code, etc.)

### Installation

1. Clone this repository
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Run the app:
   ```bash
   flutter run
   ```

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── models/
│   └── transaction.dart     # Transaction data model
├── services/
│   └── transaction_service.dart  # Transaction storage service
└── screens/
    ├── home_screen.dart          # Main screen with balance and recent transactions
    ├── add_transaction_screen.dart  # Add/Edit transaction form
    └── transaction_list_screen.dart # Full transaction list with filters
```

## Usage

### Adding a Transaction

1. Tap the "Add Transaction" button on the home screen
2. Select transaction type (Income or Expense)
3. Enter title and amount
4. Select date and optional category
5. Add optional notes
6. Tap "Add Transaction"

### Viewing Transactions

- View recent transactions on the home screen
- Tap "View All" or the list icon to see all transactions
- Filter transactions by type and date range

### Editing/Deleting Transactions

- Tap on any transaction to edit it
- Long press on a transaction in the list to delete it
- Use the delete button when editing a transaction

## Dependencies

- `flutter`: Flutter SDK
- `shared_preferences`: Local data storage
- `intl`: Date and number formatting

## License

This project is open source and available for use.

