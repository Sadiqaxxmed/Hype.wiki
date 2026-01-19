## Session Routes (Authentication)
> _**GET/session Retrieve current session data (logged-in user info).**_

> _**POST/session/login	Log in a user and create a session.**_

> _**POST/session/signup Create a new user account.**_

> _**DELETE/session/logout Log out user and delete session.**_


## User Routes
> _**GET/users/:userId	Retrieve user profile info by ID.**_

> _**PUT/users/:userId	Update user profile info (name, bio, profile_pic, etc.).**_

> _**DELETE/users/:userId Delete user account.**_

> _**GET/users/:userId/subscriptions Get all subscriptions for a user.**_


## Subscriptions Routes
> _**GET/subscriptions/:userId	Get all creators a user is subscribed to.**_

> _**POST/subscriptions	Subscribe a user to a creator (subscriber_id, creator_id).**_

> _**DELETE/subscriptions/:subscriptionId Unsubscribe a user by subscription ID.**_


## Outfits Routes
> _**GET/outfits Get all outfits.**_

> _**GET/outfits/:creatorId Get all outfits by a specific creator.**_

> _**GET/outfits/single/:outfitId Get a single outfit by ID.**_

> _**POST/outfits Create a new outfit. Payload includes title, description, is_premium, images.**_

> _**PUT/outfits/:outfitId Update an outfit (title, description, images, is_premium).**_

> _**DELETE/outfits/:outfitId Delete an outfit by ID.**_


## Products Routes
> _**GET/products Get all products.**_

> _**GET/products/:creatorId Get all products by a specific creator.**_

> _**GET/products/single/:productId Get a single product by ID.**_

> _**POST/products Create a new product. Payload includes name, brand, category, image_url, purchase_link, description, optional outfit_id.**_

> _**PUT/products/:productId Update product info.**_

> _**DELETE/products/:productId	Delete product by ID.**_


## Reviews Routes
> _**GET/reviews/:targetType/:targetId Get all reviews for a product or outfit.**_

> _**POST/reviews Add a review. Payload includes user_id, target_type, target_id, rating, review_text.**_

> _**DELETE/reviews/:reviewId Delete a review by ID.**_


## Collections Routes
> _**GET/collections/:userId Get all collections for a user.**_

> _**GET/collections/single/:collectionId Get single collection info (name, type, cover_image_url).**_

> _**POST/collections Create a new collection. Payload includes name, type, optional cover_image_url.**_

> _**PUT/collections/:collectionId Update collection info.**_

> _**DELETE/collections/:collectionId Delete a collection by ID.**_


## Collection Items Routes
> _**GET/collections/:collectionId/items Get all items in a collection.**_

> _**POST/collections/:collectionId/items Add an item to a collection. Payload: item_type (outfit/product), item_id.**_

> _**DELETE/collections/:collectionId/items/:itemId Remove an item from a collection.**_


## Saved Items Routes
> **GET/saved/:userId Get all items saved by a user.**

> **POST/saved Save an item. Payload: user_id, item_type, item_id.**

> **DELETE/saved/:savedId Remove a saved item by ID.**