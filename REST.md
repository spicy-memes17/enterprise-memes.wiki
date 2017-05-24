# REST specification

Feedback needed! This is not the final version (hopefully)

/user OR /u: POST
- /login POST?
- /{{id}}: GET, PUT, DELETE
	- /memes: as below

/memes OR /m

- /spicy: GET
- /new: GET
- /trending: GET
- {{id}}: GET, DELETE
	- /upspice: POST
	- /milddown: POST
	- /comment: GET, POST
- /hashtag/{{name}}: GET

/groups OR /g: POST

- /{{name}}: GET
	- /members: GET, PUT
	- /memes (as above)