```Ruby
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "isaac_owens832",
        createdPlaylistsIds: [11, 12],
        likedSongIds: [21, 34, 23, 22, 37, 25, 26, 29], 
        likedAlbumIds: [41, 42, 43],
        likedPlaylistIds: [12],  # Playlists current user is following 
        followerIds: [2, 3],  # Users following current user
        followedArtistIds: [31, 36],  # Artists current user is following
      },
      2: {
        id: 2,
        username: "hunter_2",
        createdPlaylistsIds: [13],
        likedSongIds: [25,29, 31, 35, 32, 33],
        likedAlbumIds: [42],
        likedPlaylistIds: [],
        followerIds: [1, 3],
        followedArtistIds: [32],
      },
      3: {
        id: 3,
        username: "test_2020",
        createdPlaylistIds: [14],
        likedSongIds: [23, 22, 30, 29, 28, 21, 33, 35],
        likedAlbumIds: [43, 41]
        likedPlaylistIds: [13, 14],
        followerIds: [1, 2],
        followedArtistIds: [33, 35]
      }
    },
    playlists: {
      11: {
        id: 11,
        creator_id: 1,
        title: "70s Funk and 80s Jams",
        description: "A collection of the grooviest, smoothest, chocolatiest grooves from the 70s and 80s",
        followerIds: [2],
        likerIds: [2],
        trackIds: [21, 22, 23, 24]
      },
      12: {
        id: 12,
        creator_id: 1,
        title: "The Groove Connection",
        description: "Sit back and relax while these groove ballads take you away.  Taking your time never felt so good."
        followerIds: [3]
        likerIds: [2, 3]
        trackIds: [21, 22, 26]
      },
      13: {
        id: 13,
        creator_id: 2,
        title: "Break Beats for your lyfe!",
        description: "Needing an energetic kick?  These break beats are sure to get your toes tingling and blood p-p-pumping!"
        followerIds: [1, 3]
        likerIds: [1, 3]
        trackIds: [22, 23, 26, 21]
      },
      14: {
        id: 14,
        creator_id: 3,
        title: "Classic Jazz",
        description: "Hits from Jazz greats like Charlie Parker, Charles Mingus, Alice Coltrane, and much much more. Can you dig?"
        followerIds: [1, 2]
        likerIds: [2]
        trackIds: [21, 23, 25]
      }
    },
    tracks: {
      21: {
        id: 21,
        title: "BLOOD.",
        aws_url: "http://aws.sample.com/1234",
        album_id: 41,
        likerIds: [1. 2. 3],
      },
      22: {
        id: 22,
        title: "DNA.",
        aws_url: "http://aws.sample.com/1234",
        album_id: 41,
        likerIds: [1. 2. 3]
      },
      23: {
        id: 23,
        title: "YAH.",
        aws_url: "http://aws.sample.com/1234",
        album_id: 41,
        likerIds: [1. 2. 3]
      },
      24: {
        id: 24,
        title: "ELEMENT.",
        aws_url: "http://aws.sample.com/1234",
        album_id: 41,
        likerIds: [1. 2. 3]
      },
      25: {
        id: 25,
        title: "FEEL.",
        aws_url: "http://aws.sample.com/1234",
        album_id: 41,
        likerIds: [1. 2. 3]
      },
      26: {
        id: 26,
        title: "HUMBLE.",
        aws_url: "http://aws.sample.com/1234",
        album_id: 41,
        likerIds: [1. 2. 3]
      }
    },
    artists: {
      31: {
        id: 31,
        name: "Kendrick Lamar",
        followerIds: [1, 2, 3],
        albumIds: [41],
        biography: "Kendrick Lamar Duckworth is an American rapper, songwriter, record producer. He is regarded by many critics and contemporaries as one of the most influential artists of his generation, and often cited as one of the greatest rappers of all time..."
      },
      32: {
        id: 32,
        name: "Solange Knowles"
        followerIds: [1, 2]
        albumIds: [43],
        biography: "Solange Piaget Knowles, also known mononymously as Solange, is an American singer, songwriter, record producer, performance artist, and actress..."
      },
      33: {
        id: 33,
        name: "Matmos"
        followerIds: [1]
        albumIds: [44],
        biography: "Matmos is an experimental electronic music duo originally from San Francisco but now residing in Baltimore. M. C. Schmidt and Drew Daniel are the core members, but they frequently include other artists on their records and in their performances, including notably J Lesser..."
      },
      34: {
        id: 34,
        name: "Alice Coltrane"
        followerIds: [3]
        albumIds: [42],
        biography: "Alice Coltrane, also known by her adopted Sanskrit name Turiyasangitananda or Turiya Alice Coltrane, was an American jazz musician and composer, and in her later years a swamini..."
      },
      35: {
        id: 35,
        name: "Flying Lotus"
        followerIds: [1, 2, 3]
        albumIds: [53],
        biography: "Steven Ellison, known by his stage name Flying Lotus or sometimes FlyLo, is an American record producer, musician, DJ, filmmaker, and rapper from Los Angeles, California. He is also the founder of the record label Brainfeeder..."
      },
      36: {
        id: 36,
        name: "Beyonce"
        followerIds: [1, 2, 3]
        albumIds: [56],
        biography: "Beyoncé Giselle Knowles-Carter is an American singer, songwriter, record producer, dancer, and actress. Born and raised in Houston, Texas, Beyoncé performed in various singing and dancing competitions as a child..."
      }
    },
    albums: {
      41: {
        id: 41,
        title: "DAMN.",
        artist_id: "31",
        year: "2017",
        trackIds: [21, 22, 23, 24, 25, 26],
        likerIds: [1, 2, 3]
      },
      42: {
        id: 42,
        title: "Journey in Satchinananda",
        artist_id: 34,
        year: "1971",
        trackIds: [27, 28, 29, 30, 31],
        likerIds: [2]
      },
      43: {
        id: 43,
        title: "A Seat at the Table",
        artist_id: 32,
        year: "2016",
        trackIds: [32, 33, 34, 35, 35, 37],
        likerIds: [1, 3]
      }
    }
    genres: {
      1: {
        category: "Hip-Hop",
        playlistIds: [14, 15, 16]
      },
      2: {
        category: "Rock and Roll",
        playlistIds: [17, 18, 19]
      }
      3: {
        category: "Workout",
        playlistIds: [20, 21, 22]
      }
    }
  },
  ui: {
    modalHidden: true/false
  },
  errors: {
    login: ["Invalid password/username"],
    form: ["Title cannot be blank"],
    search: ["No results found for <query>"]
  },
  session: { currentUserId: 1 }
}
```