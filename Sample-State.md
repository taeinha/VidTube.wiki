```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "taeinha",
        email: "taeinha@gmail.com",
        uploaded_videos: [3,5,7]
      },
      2: {
        id: 2,
        username: "mochi",
        email: "mochi@gmail.com",
        uploaded_videos: [10,14,16]
      },
      5: {
        id: 5,
        username: "truman",
        email: "truman@gmail.com",
        uploaded_videos: [6, 8, 11, 12, 13, 15]
      }
    },
    videos: {
      3: {
        id: 3,
        title: "day in the life of mochi",
        description: "very fluffy and cute cat",
        view_count: 15000,
        url: "https://aws.amazon.com/websites/reinvent2014-videos/",
        uploader_id: 1
      },
      10: {
        id: 10,
        title: "My favorite food",
        description: "beef only please",
        view_count: 100000,
        url: "https://aws.amazon.com/websites/reinvent2014-videos/",
        uploader_id: 2
      },
      11: {
        id: 11,
        title: "how awesome are golden retrievers",
        description: "most friendly dog ever",
        view_count: 700000,
        url: "https://aws.amazon.com/websites/reinvent2014-videos/",
        uploader_id: 5
      }
    },
    likes: {
      1: {
        id: 1,
        user_id: 2,
        video_id: 3,
        like_type: "like"
      },
      2: {
        id: 2,
        user_id: 2,
        video_id: 11,
        like_type: "dislike"
      },
      3: {
        id: 3,
        user_id: 5,
        video_id: 10,
        like_type: "like"
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 1,
        video_id: 10,
        parent_comment_id: null,
        reply_ids: [5,7,9],
        body: "too cute!"
      },
      2: {
        id: 2,
        user_id: 2,
        video_id: 11,
        parent_comment_id: null,
        reply_ids: [3,4],
        body: "this is a bad video!"
      },
    }
  },
  ui: {
    loading_screen: true
  },
  errors: {
    login: ["Password must have more than 6 characters!"],
    videoForm: ["Title cannot be blank!"],
    commentForm: ["Body cannot be blank!"]
  },
  session: {
    current_user_id: 1
  }
}
```