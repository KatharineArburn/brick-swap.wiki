# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## All Lego Sets

  * `GET /api/lego` - get all lego sets *with queries for search filter 
  * `POST /api/lego` - post new lego set

## User Lego Sets

  * `GET /api/profile/:userid` - view users lego sets
  * `PUT /api/lego/:legoid`- update lego set that you own
  * `DELETE /api/lego/:legoid` - delete lego set that you own

## Tags
  
  * `GET /api/lego/:legoid/tags` - view lego set tags
  * `POST /api/lego/:legoid/tags` - add new tags to lego the user owns
  * `PUT /api/lego/:legoid/tags` - update tags to lego
  * `DELETE /api/lego/:legoid/tags` - delete tags on a lego set

## Direct Messages
  
  * `GET /api/profile/:userid/inbox` - view message inbox
  * `GET /api/profile/:userid/outbox` - view message outbox
  * `POST /api/profile/:userid/outbox` - sent a new message
  * `DELETE /api/profile/:userid/inbox` - delete message thread

## Wishlist
  
  * `GET /api/profile/:userid/wishlist` - view user wishlist
  * `POST /api/profile/:userid/wishlist` - add set to users wishlist
  * `DELETE /api/profile/:userid/wishlist` - delete set from wishlist