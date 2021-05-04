# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
***

## Comments
* Logged in users should be able to post, edit, delete comments on clips.
* ```POST /api/clip/:id/comment```
* ```DELETE /api/clip/:id/comment/:id```
* ```PATCH /api/clip/:id/comment/:id```

***
## Likes
* Logged in users should be able to like and unlike all clips.
* ```POST /api/clip/:id/like```
* ```DELETE /api/clip/:id/like/:id```

***
## Uploading Images
* Logged in users should be able to upload a clip.
* ```POST /api/upload```
