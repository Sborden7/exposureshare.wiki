Frontend Routes . 

/login . 
/signup . 
/home - home page with new photos . 
/users/:userId - profile page for a user (different for logged in user and other users) . 
/photos/new - upload a photo . 
/photos/:photoID - show a specific photo . 
/photos/:photoID/edit - update a specific photo . 
  
API Endpoints
  
users . 
  GET /api/users - returns info on a user . 
  POST /api/users - sign up . 
  
photos . 
  GET /api/photos - returns photos (filtered by data/params) . 
  GET /api/photos/:id - returns a specific photo . 
  POST /api/photos - creates a new photo . 
  PATCH /api/photos/:id - edit a photo . 
  DELETE /api/photos/:id - delete a photo . 
  
comments . 
  POST /api/comments - creates a new comment . 
  PATCH /api/comments/:id - edits a comment . 
  DELETE /api/comments/:id - deletes a comment . 
  
likes . 
  POST /api/likes - like a photo . 
  DELETE /api/likes - unlike a photo . 