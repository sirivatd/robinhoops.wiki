# Sample State
```js
{
entities: {
  users: {
    3: {
      id: 3,
      username: 'donsirivat',
      }
  },
  athletes: {
    1: {
      id: 1,
      name: 'Lebron James',
      twitterSentimentPositive: 84,
      twitterSentimentNegative: 16,
      twitterHandle: '@kingjames',
      jerseyNumber: 23,
      teamName: 'Los Angelos Lakers',
      position: 'Small Forward',
      ...
    }
  },
  stocks: {
  	1: {
    	id: 1,
        athleteId: 3,
        quantity: 1000000,
        price: 202.12,
        symbol: 'LJAMES',
        }
  }
  orders: {
        1: {
    	id: 1,
      userId: 3,
      postId: 4
    }
  }
session: {
   currentUser: 1
    },
ui: {
   modalOpen: true
    },
errors: {
   login: ['Invalid credentials'],
   buy: ['Oops looks like this order will exceed your total spending power'],
   sell: ['You are trying to sell more shares than you own']
    }
}
```