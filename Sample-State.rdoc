{
  entities: {
    books: {
      1: {
        id: 1,
        title: "100 years of solitude",
        author_id: "Gabriel García Márquez",
        publish_date: "May 30, 1967",
        img_url: "https://images-na.ssl-images-amazon.com/images/I/61O-ltKJb9L._SX330_BO1,204,203,200_.jpg",
        description: "One Hundred Years of Solitude is the story of seven generations of the Buendía Family in the town of Macondo. The founding patriarch of Macondo, José Arcadio Buendía, and Úrsula Iguarán, his wife (and first cousin), leave Riohacha, Colombia, to find a better life and a new home.",
      },
      
      2: {
        id: 2,
        title: "Anna Karenina",
        author_id: "Lev Nikolayevich Tolstoy",
        publish_date: "1877",
        img_url: "https://global.oup.com/academic/covers/pop-up/9780199232086",
        description: "Anna Karenina has a cold marriage with her husband, Count Alexei Karenin, and they have a son. Anna meets the cavalry officer Count Vronsky at the train station and they feel attracted by each other. ... Meanwhile, a farmer named Levin pines for Princess Kitty, who only has eyes for Vronsky.",
      },
      3: {
        id: 3,
        title: "The Adventures of Tom Sawyer",
        author_id: "Mark Twain",
        publish_date: "1876",
        img_url: "https://i.gr-assets.com/images/S/compressed.photo.goodreads.com/hostedimages/1448962311i/17214567.jpg",
        description: "The Adventures of Tom Sawyer by Mark Twain is an 1876 novel about a young boy growing up along the Mississippi River. It is set in the 1840s in the fictional town of St. Petersburg, inspired by Hannibal, Missouri, where Twain lived as a boy.",
      }
    },
    users: {
      1: {
        id: 1,
        username: "Chao",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
        shelves: [1, 2]
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
        shelves: [4, 6]
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        shelves: [3, 5]
      }
    }
    shelves: {
      1: {
        id: 1,
        title: "Books I've Read",
        user: 1,
        books: [1, 3]
      }
      2: {
        id: 2,
        title: "Favorite Books",
        user: 1,
        books: [1]
      }
      2: {
        id: 3,
        title: "Favorite Books",
        user: 25,
        books: []
      }
    Reviews: {
        1: {
            id: 1,
            user_id: 1,
            book_id: 1,
            score: 5,
            body: “More lucidity, wit, wisdom, and poetry than is expected from 100 years of novelists, let alone one man.”
        }
        2: {
            id: 2,
            user_id: 25,
            book_id: 2,
            score: 5,
            body: “There is a reason Anna Karenina is a classic. The truths espoused in the book are timeless and are relevant just as much today as when the book was first published.”
        }
        2: {
            id: 3,
            user_id: 25,
            book_id: 1,
            score: 5,
            body: “The first piece of literature since the Book of Genesis that should be required reading for the entire human race.”
        }
    },
      
    }
  },
  ui: {
    loading: true/false
    modal: "signup"/"login",
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    // NOTE: This user is not stored in the users slice as well
    // If we do want to store it there, we only need an ID here
    // For example: `currentUserId: 57`
    currentUser: {
      id: 57,
      username: "blue_hawk",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}