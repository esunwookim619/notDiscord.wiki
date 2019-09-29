**Users**

| column          	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| email           	| string    	| not null, indexed, unique 	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	| 

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

**Servers**

| column      	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| admin_id    	| integer   	| not null, foreign key 	|
| server_name 	| string    	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|

* admin_id references users
* index on admin_id

**ServerMemberships**

| column     	| data type 	| details               	|
|------------	|-----------	|-----------------------	|
| id         	| integer   	| not null, primary key 	|
| server_id  	| integer   	| not null, foreign key 	|
| member_id  	| integer   	| not null, foreign key 	|
| created_at 	| datetime  	| not null              	|
| updated_at 	| datetime  	| not null              	|

* server_id references servers
* member_id references users

**Channels**

| column       	| data type 	| details               	|
|--------------	|-----------	|-----------------------	|
| id           	| integer   	| not null, primary key 	|
| channel_name 	| string    	| not null              	|
| server_id    	| integer   	| not null, foreign key 	|
| created_at   	| datetime  	| not null              	|
| updated_at   	| datetime  	| not null              	|

* server_id references servers
* Private Channels?

**Messages**

| column     	| data type 	| details               	|
|------------	|-----------	|-----------------------	|
| id         	| integer   	| not null, primary key 	|
| body       	| string    	| not null              	|
| channel_id 	| integer   	| not null, foreign key 	|
| author_id  	| integer   	| not null, foreign key 	|
| created_at 	| datetime  	| not null              	|
| updated_at 	| datetime  	| not null              	|

* channel_id references channels
* author_id references users

**direct_messages**

| column     	| data type 	| details               	|
|------------	|-----------	|-----------------------	|
| id         	| integer   	| not null, primary key 	|
| body       	| string    	| not null              	|
| receiver_id 	| integer   	| not null, foreign key 	|
| author_id  	| integer   	| not null, foreign key 	|
| created_at 	| datetime  	| not null              	|
| updated_at 	| datetime  	| not null              	|

* receiver_id references users
* author_id references users




