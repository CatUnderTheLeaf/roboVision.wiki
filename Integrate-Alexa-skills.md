### Get a local web server with public URL
ngrok instantly creates an authenticated, public HTTPS URL for your app running locally. To launch the interface with Alexa download [ngrok](https://ngrok.com/download) and create an [account](https://dashboard.ngrok.com/signup) then setup ngrok with your key
```
./ngrok authtoken <YOUR-KEY>
```
Then start the ngrok web server with
```
./ngrok http 5000
```
> The link that provides ngrok is an Endpoint to your Alexa Skill

### Install libraries to communicate between your server and Alexa
```
$ pip install ask-sdk
$ pip install Flask
$ pip install flask-ask-sdk
```
### Create Alexa Skill
- sign up/in into an Amazon developer account
- go to [alexa skills](https://developer.amazon.com/alexa/console/ask)
- click on `Create skill`
- pick a name, check `other` as type of experience, `custom` as a model, `provision your own` as hosting services
- wait for model build
- go to `Invocation Name` and type smth like "activate robot control"
- go to `Intents`and create custom intent with a name 'DriveIntent', add there word samples "drive backward", "drive forward"
- add custom intent with a name 'PauseIntent' add there word sample "pause"
- go to `Endpoints` section and select `HTTPS` and past there your link from ngrok and 'My development endpoint is a sub-domain....'
- save and build your skill
- now go to the `Test` tab in the heading, enable skill testing in `development`, now you can type your words or speak into micro

