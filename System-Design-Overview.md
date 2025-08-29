# System Design 8-26-2025

_Building TinyURL/Bit.ly_
_Requirements_
* Create short URL - given long URL return short URL string on a timer
* Fetch short URL - redirects to original long URL
<br>URLs create 600 mil/month and 10 billion redirects
<br>8 characters A-Z 0-9 3 trillion possibilities


_Building facebook like button_
* visible on facebook and external 
* person can like and dislike a post
* when post comes up theres attached count of likes
* maybe paritioned to the user
functions:<br>
isPostLiked(user,post_id)->bool<br>
likePost(user,post_id)->void<br>
unlikePost(user,post_id)->void<br>
likeCount(post_id)->long<br>

capacity est: 60k likes per second, 600 like per second max/post