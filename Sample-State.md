```js 

{
  entities: {
    display_games: {
      1: {
        id: 1,
        name: 'game 1',
        price: 'price 1'
      },
      2: {
        id: 2,
        name: 'game 2',
        price: 'price 2'
      },
    }
    user: {
      id: 1,
      username: 1
    },
    cart: {
      1: {
        id: 1,
        name: 'game 1',
        price: 'price 1'
      },
      2: {
        id: 2,
        name: 'game 2',
        price: 'price 2'
      },
    },
    library: {
      1: {
        id: 1,
        name: 'game 1',
        price: 'price 1'
      },
      2: {
        id: 2,
        name: 'game 2',
        price: 'price 2'
      },
    },
    review: {
      1: {
        id: 1,
        user_id: 1,
        game_id: 1,
        recommend: true,
        description: 'description 1'
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}