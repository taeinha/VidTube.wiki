Components structure:
* `Root`
  * `App`
    * `NavBar`
    * `Main Component` (is sidebar part of main or another component?)
    * `Footer`

Routes defined in Main Component:
* `/`
  * `VideoIndex`
    * `VideoIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/videos`
  * `VideoIndex`
    * `VideoIndexItem`
* `/users/:user_id`
  * `ChannelComponent`
  * `VideoIndex`
    * `VideoIndexItem`
* `/videos/:video_id`
  * `VideoShow`
    * `CommentIndex` (TBD)
* `/videos/:video_id/edit`
  * `VideoForm`
* `/videos/new`
  * `VideoForm`
* `/results`
  * `VideoIndex`
    * `VideoIndexItem`
