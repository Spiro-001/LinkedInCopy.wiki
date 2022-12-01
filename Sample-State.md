```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "new job today!",
        authorId: 2,
        authorType: user
      }
    },
    users: {
      3: {
        id: 3,
        username: "Valerie0114",
        email: "valerie22@gmail.com"       
      },
      5: {
        id: 7,
        username: "JohhnyT88",
        email: "johnnyt88@gmail.com"
      }
    },
    likes: {
        1: {
           id: 1, 
           authorId: 2,
           authorType: group,
           postId: 1
        }
    }
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUser: 25 }
}
```