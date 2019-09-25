{
  entities: {
    users: {
      1: {
        id: 1,
        username: "MaximJK"
        email: "MaxKoiwai@aaonline.com"
        bookshelf_id: 1
      },
      2: {
        id: 2,
        username: "FaulknerFiend"
        email: FaulknerFnatic@hotmail.com
        bookshelf_id: 2
      },
      3: {
        id: 3,
        username: "MysteryMan"
        email: "pageturner69@yahpp.com"
        bookshelf_id: 3
      }
    },
    books: {
      11: {
        id: 2738,
        title: "Absalom, Absalom!",
        review_ids: [1351, 1233, 1513],
        author: "William Faulker" 
        body: "Published in 1936, Absalom, Absalom! is considered by many to be William Faulkner's masterpiece. Although the novel's complex and fragmented structure poses considerable difficulty to readers, the book's literary merits place it squarely in the ranks of America's finest novels. The story concerns Thomas Sutpen, a poor man who finds wealth and then marries into a respectable family. His ambition and extreme need for control bring about his ruin and the ruin of his family. Sutpen's story is told by several narrators, allowing the reader to observe variations in the saga as it is recounted by different speakers. This unusual technique spotlights one of the novel's central questions: To what extent can people know the truth about the past?",
        readStatus: "Read",
        cover_url: https://i.gr-assets.com/images/S/compressed.photo.goodreads.com/books/1388474680l/373755.jpg     },
      11: {
        id: 2738,
        title: "The Magus",
        review_ids: [1251, 333, 666],
        author: "John Fowles" ,
        body: This daring literary thriller, rich with eroticism and suspense, is one of John Fowles's best-loved and bestselling novels and has contributed significantly to his international reputation as a writer of the first degree. At the center of The Magus is Nicholas Urfe, a young Englishman who accepts a teaching position on a remote Greek island, where he befriends a local millionaire. The friendship soon evolves into a deadly game, in which reality and fantasy are deliberately manipulated, and Nicholas finds that he must fight not only for his sanity but for his very survival.,
        readStatus: "Want to Read",
        cover_url: https://
i.grassets.com/images/S/compressed.photo.goodreads.com/books/1441323311l/16286._SY475_.jpg
     },
    bookshelves: {
      10: {
        user_id: 1,
        book_ids: [1223, 1243, 5255]
      },
      11: {
        user_id: 2,
        book_ids: [6354, 4356, 3565]
      },
      12: {
        user_id: 3,
        book_ids: [3456, 5434, 6543, 565, 5645]
      },
    }
    reviews: {
      10: {
        user_id: 1,
        book_id: 1223,
        body: "Pretty funny for a tragedy!"
        rating: 4
      },
      11: {
        user_id: 2,
        book_id: 1223,
        body: "Would be outlawed in a just world >.<."
        rating: 1
      },
    }

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Must leave a rating"],
  },
  session: { currentUserId: 13 }
}