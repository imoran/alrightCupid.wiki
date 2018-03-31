## alrightCupid Sample State

```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        body: "Blue or Green?",
        user_id: 11,
        response: "Green"
      },
      2: {
        id: 2,
        body: "Sons of Anarchy or Breaking Bad?",
        user_id: 25,
        response: "Sons of Anarchy"
      },
      3: {
        id: 3,
        body: "iPhone or Android?",
        user_id: 25,
        response: "iPhone"
      }
    },
    users: {
      11: {
        id: 11,
        username: "Brian",
        img_url: "http://coolpic.jpg",
        description: "I like cats..."
      }
      23: {
        id: 23,
        username: "Steven",
        img_url: "http://coolpic.jpg",
        description: "chill"
      },
      25: {
        id: 25,
        username: "Macie",
        img_url: "http://coolpic.jpg",
        description: "Really funny...."
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    login: ["Password too short"]
    login: ["Username taken"]
  },
  session: {
    id: 57,
    username: "Bruce",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```
