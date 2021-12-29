# Tables
The database contains four tables:
* users - contains information about the registered users
* drawings - contains information about picture (id, author) and the picture itself (its bytes)
* subscribers - pairs of users: a user id and its follower.
* chats - contains messages - sender, receiver, image ids.
# Creation scripts
## users

## drawings
`CREATE TABLE IF NOT EXISTS drawings (id SERIAL PRIMARY KEY, author_id INT NOT NULL, image BYTEA NOT NULL, CONSTRAINT fk_author FOREIGN KEY(author_id)  REFERENCES users(id));`
## subscribers
`CREATE TABLE IF NOT EXISTS subscribers (   
 id SERIAL PRIMARY KEY,  
 user_id INT NOT NULL,  
 subscriber_id INT NOT NULL,  
 CONSTRAINT fk_user FOREIGN KEY(user_id) REFERENCES users(id),  
 CONSTRAINT fk_subscriber FOREIGN KEY(subscriber_id) REFERENCES users(id),  
 UNIQUE (user_id, subscriber_id)  
);`

## chats
