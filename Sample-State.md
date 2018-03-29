## alrightCupid Sample State

```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        body: "What's your favotite color?",
        user_id: 11,
        response: "Green"
      },
      2: {
        id: 2,
        body: "Whats your favorite TV show?",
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
        username: "Gene",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "Steven",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "Macie",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: {
    id: 57,
    username: "Bruce",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```
