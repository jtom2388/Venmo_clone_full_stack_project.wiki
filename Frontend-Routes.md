```Our components are organized as follows:

    • **Root**
        ◦ **App**
            ▪ NavBar
            ▪ Splash Page
            ▪ Footer

`The following routes, defined in App, will render components between NavBar and Footer.`

    • **/**
        ◦ Splash
    • **/login**
        ◦ SessionForm
    • **/signup**
        ◦ SessionForm
    • **/feed**
        ◦ TransactionIndex
        ◦ TransactionItem
        ◦ Friends
    • **/users/:userId**
        ◦ ProfileComponent
        ◦ MyTransactionIndex
        ◦ MyTransactionItem
        ◦ Friends
        ◦ Incomplete payments
    • **transactionsnew**
        ◦ transactionForm
```