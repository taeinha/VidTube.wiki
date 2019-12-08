## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### users
* `GET /api/users` - return nonsensitive data on all users
* `POST /api/users` - create a new user

### session
* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

### videos
* `GET /api/videos` - return data on all videos
* `GET /api/videos/:id` - return all data on a single video
* `POST /api/videos` - create a video
* `PATCH /api/videos/:id` - update a video
* `DELETE /api/videos/:id` - delete a video

### video_likes
* `POST /api/videos/:video_id/likes` - logged in user like or dislike a video
* `DELETE /api/videos/:video_id/likes` - remove logged in user's like or dislike on a video

### comments
* `GET /api/videos/:video_id/comments` - view comments for a video
* `POST /api/videos/:video_id/comments` - create a comment for a video (if logged in)
* `PATCH /api/comments/:id` - edit logged in user's comment for a video
* `DELETE /api/comments/:id` - delete logged in user's comment for a video

### comment_likes
* `POST /api/comments/:comment_id/likes` - logged in user like or dislike a comment
* `DELETE /api/comments/:comment_id/likes` - remove logged in user's like or dislike on a comment