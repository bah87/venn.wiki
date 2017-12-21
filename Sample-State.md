`{`
`  entities: {`
`    chirps: {`
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        author_id: 11,
        likes: 12,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        author_id: 25,
        likes: 45,
        current_user_likes: true
      },
      3: {
        id: 3,
        body: "mayhaps I will sleep for the winter",
        author_id: 25,
        likes: 16,
        current_user_likes: true
      }
    }