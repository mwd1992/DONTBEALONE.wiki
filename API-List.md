### Login

We don't use normal password. Instead, we use an answer to a secure question as a password. So, when a user wants to login, we will show the question to the user based on the username or email he/she inputs. This question also acts as a tip to remind the user what the password is. Everyone has something engraved.

##### API

* Get question
	
	        Endpoint: /api/detective/question
	        Http method: GET
            Params: username/email(at least one must be provided)
            Return: question
            Example: /api/detective/question?username=ward
        
* Login(maybe use spring oauth2 instead)

		Endpoint: /api/login
		Http method: POST
		Params: username/email(at least one must be provided), password
		Return: user information
		Example: /api/login?username=ward&password=password


### Detective
Everyone is a detective. We hope everyone can discovery the beauty of life.

##### API 

* Create Detective

		Endpoint: /api/detective
		Http method: POST
		Params: username/email(at least one must be provided), password, phone, question
		Return: user information
		Example: /api/detective?username=ward&password=password&phone=123&question=question
		
### Game

##### API

* Create Game

		Endpoint: /api/game
		Http method: POST
		Params: author, summary, truth
		Return: question information
		Example: /api/game?author=ward&summary=summary&truth=truth
		
* Get all games

		Endpoint: /api/games
		Http method: GET
		Params: no
		Return: A list of games
		Example: /api/games
		
* Get games by author

		Endpoint: /api/games/{author}
		Http method: GET
		Params: author
		Return: games created by author
		Example: /api/games/ward
		
### Version
This is used for health check.

* Get version

		Endpoint: /api/version
		Http method: GET
		Params: no
		Return: version of api
		Example: /api/version

		