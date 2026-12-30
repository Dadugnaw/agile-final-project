As a User,
I need the ability to create a product in the catalog,
So that I can create products in the catalog easily.

Acceptance Criteria
Given the user is authorized to create products and is on the product creation page.
When the user enters all required product information and submits the form.
Then the system should save the product in the catalog and display a success message.

As a user,
I need the ability to retrieve a product from the catalog,
So that I can view the details of a specific product.

Acceptance Criteria
Given a product exists in the catalog.
When the user requests the product using its valid product ID.
Then the system should return the product details successfully.

AS a user,
I need the ability to update a product in the catalog,
So that I can change the details of the product in the backlog.

Acceptance Criteria
Given a product exists in the catalog and the user is authorized to update it
When the user modifies the product information and submits the update request
Then the system should save the updated information and display a success message

As a user,
I need the ability to delete a product from the catalog,
So that I can delete products.

Acceptance Criteria
Given a product exists in the catalog and the user is authorized to delete it
When the user submits a delete request for that product
Then the system should remove the product from the catalog and display a success message

As a user,
I need the ability to Like a product in the catalog,
So that I can express my interest in the products.

Acceptance Criteria
Given a product exists in the catalog and the user is authenticated
When the user clicks the Like button
Then the system should register the user's like and display the updated like count
