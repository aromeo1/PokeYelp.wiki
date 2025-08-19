—-Pokemon

GET /pokemon - List all Pokémon

POST /pokemon - Add a Pokémon

GET /pokemon/:id - View one Pokémon

PATCH /pokemon/:id - Update Pokémon

DELETE /pokemon/:id - Delete Pokémon

—-Reviews

GET /pokemon/:id/reviews - Get all reviews for a Pokémon

POST /pokemon/:id/reviews - Add a review for a Pokémon

GET /reviews/:id - Get a specific review

PATCH /reviews/:id - Edit your review

DELETE /reviews/:id - Delete your review

-—Images

GET /images - Get all images

GET /images/:id - Get a specific image

GET /pokemon/:id/images - Get all images for a Pokémon

POST /pokemon/:id/images - Upload an image for a Pokémon

PATCH /images/:id - Update an image

DELETE /images/:id - Delete an image

—-Lists

GET /lists - Get all lists

POST /lists - Create a list

GET /lists/:id - Get a specific list

PATCH /lists/:id - Update a list

DELETE /lists/:id - Delete a list

POST /lists/:id/pokemon/:pokemon_id - Add Pokémon to list

DELETE /lists/:id/pokemon/:pokemon_id - Remove Pokémon from list

