Bienvenue sur le Wiki

# Rules

# Routes
* Home 
* Account
* -- Account/Login
* -- Account/SignIn
* -- Account/logOut
* -- Account/manage/:id
* -- Account/orders/
* ---- Account/order/:id
* ------ Account/order/:id/invoice
* Game
* -- Game/Manage/:id
* -- Game/Invite/:Friend
* -- Game/Invite/:Anonymous
* -- Game/Cancel/:id
* -- Game/Create
* -- Game/play/:id
* Shop
* -- Shop/Cart
* -- Shop/Buy
* Rules
* Contact
* Roadmap
* Share

# Game specifications
A game room has an unique ID. A game room must be associated to a owner user (the one who created the room) and can be associated to another user (who has been invited or accepted by the owner). It's not possible to have more than 2 users per room. 

A game room is automatically deleted when a user win. A game room is automatically destroy after 3 months (even if neither of the player won the game). 