```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: Jordan Tom
      },
      2: {
        id: 2,
        username: Ryan Fong
      },
      3: {
        id: 3,
        username: Brian Wagner
      }
    },
    accounts: {
      2: {
        id: 2,
        account_number: 
        balance: 5000
        user_id: 2
      },
      1: {
        id: 1,
        account_number: 
        balance: 8000
        user_id: 1
      }
    },
    transactions: {
      5: {
        Id: 5,
        payerId: 2
        recipientId: 1
        transactionAMT: 20
        Body: 'Gas'
      },
      11: {
        Id: 11,
        payerId: 3
        recipientId: 2
        transactionAMT: 25
        Body: 'Drinks'
      },
      3: {
        Id: 3,
        payerId: 1
        recipientId: 2
        transactionAMT: 850
        Body: 'Rent'
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    transactionForm: ["Text body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```