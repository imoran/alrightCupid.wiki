## alrightCupid Sample State

```json
{
  entities: {
    questions: {
      1: {
        id: 1,
        category: "Colors",
        title: "Blue or Green?"
      },
      2: {
        id: 2,
        category: "TV Shows",
        title: "Sons of Anarchy or Breaking Bad?"
      }
    },
    users: {
      11: {
        id: 11,
        username: "Brian",
        location: "San Francisco, CA",
        age: 24,
        img_url: "http://coolpic.jpg",
        password_digest: "fef67esghzT&",
        session_token: "387HDGFUSDYfhsdgf2e",
        description: "I like cats..."
      }
      23: {
        id: 23,
        username: "Steven",
        location: "El Cerrito, CA"
        age: 31,
        img_url: "http://coolpic.jpg",
        password_digest: "HHIUSofetfdsvc826",
        session_token: "fhsrfggdsTFG8787",
        description: "chill"
      },
    }
  },
  answer: {
    1: {
      id: 1,
      question_id: 1,
      title: "Green"
    },
    2: {
      id: 2,
      question_id: 2,
      title: "Sons of Anarchy"
    },
  },
  response: {
    1: {
      id: 1,
      question_id: 1,
      answer_id: 2,
      user_id: 2
    },
    2: {
      id: 2,
      question_id: 2,
      answer_id: 1,
      user_id: 1
    },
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