## IG Clone Sample State

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Dr_ross",
        name: "Ross Geller",
        img_url: "https://randompicturegenerator/1.jpg"
      },
      2: {
        id: 2,
        username: "_rach",
        name: "Rachel Green",
        img_url: "https://randompicturegenerator/2.jpg"
      },
      3: {
        id: 3,
        username: "drake_ramoray",
        name: "Joey Tribbiani",
        img_url: "https://randompicturegenerator/3.jpg"
      },
    },
    pictures: {
      1: {
        id: 1,
        caption: "Central Perk",
        author_id: 7,
        img_url: "https://randompicturegenerator/4.jpg"
      },
      2: {
        id: 2,
        caption: "NYC",
        author_id: 5,
        img_url: "https://randompicturegenerator/5.jpg"
      },
      3: {
        id: 3,
        caption: "Ben",
        author_id: 1,
        img_url: "https://randompicturegenerator/6.jpg"
      }
    },
    likes: {
      1: {
        id: 1,
        author_id: 3,
        picture_id: 7
      },
       2: {
        id: 2,
        author_id: 8,
        picture_id: 15
      },
       3: {
        id: 3,
        author_id: 3,
        picture_id: 12
      }
    },
    comments: {
       1: {
        id: 1,
        author_id: 3,
        picture_id: 7,
        body: "Joey doesn't share food"
      },
       2: {
        id: 2,
        author_id: 1,
        picture_id: 9,
        body: "Pivot"
      },
       3: {
        id: 3,
        author_id: 5,
        picture_id: 4,
        body: "Unagi"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username and/or password"],
    picture_upload: ["Must upload valid file"],
    add_comment: ["Comment cannot be blank"]
  },
  session: { id: 4 },

}
    
      
        