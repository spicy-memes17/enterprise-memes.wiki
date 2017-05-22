# REST specification

Feedback needed! This is not the final version (hopefully)

/user

- /create POST
- /login POST?
- /{{id}}: GET, PUT, DELETE
	- /memes: GET

/memes

- /spicy: GET
- /new: GET
- /trending: GET
- {{id}}: GET, DELETE
	- /upspice: POST
	- /milddown: POST
	- /comment: GET, POST
- /hashtag/{{name}}: GET

/groups: POST

- /{{name}}: GET
	- /members: GET, PUT
	- /memes (as above)