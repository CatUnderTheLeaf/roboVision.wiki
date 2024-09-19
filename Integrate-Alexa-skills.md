### Get a local web server with public URL
ngrok instantly creates an authenticated, public HTTPS URL for your app running locally. To launch the interface with Alexa download [ngrok](https://ngrok.com/download) and create an [account](https://dashboard.ngrok.com/signup) then setup ngrok with your key
```
./ngrok authtoken <YOUR-KEY>
```
Then start the ngrok web server with
```
./ngrok http 5000
```
You can also claim one free static domain and run it with 
```
ngrok http --domain=<YOUR-STATIC-DOMAIN-NAME> 80

```
> The link that provides ngrok is an Endpoint to your Alexa Skill

### Install libraries to communicate between your server and Alexa
```
pip install ask-sdk
pip install Flask
pip install flask-ask-sdk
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

### Create a Flask app and a ROS2 Node
- create a `voice_commands` package
```
ros2 pkg create --build-type ament_python --license Apache-2.0 voice_commands
```
- add new file `voice_commands/voice_commands/alexa_interface.py`
```python
#!/usr/bin/env python3

from flask import Flask
from ask_sdk_core.skill_builder import SkillBuilder
from flask_ask_sdk.skill_adapter import SkillAdapter

from ask_sdk_core.dispatch_components import AbstractRequestHandler, AbstractExceptionHandler
from ask_sdk_core.utils import is_request_type, is_intent_name
from ask_sdk_core.handler_input import HandlerInput
from ask_sdk_model import Response
from ask_sdk_model.ui import SimpleCard

import rclpy
from rclpy.node import Node

import threading

threading.Thread(target=lambda: rclpy.init()).start()

class CmdVelPublisher(Node):
    def __init__(self):
        super().__init__('cmd_vel_publisher')

pub = CmdVelPublisher()

class LaunchRequestHandler(AbstractRequestHandler):
    def can_handle(self, handler_input):
        # type: (HandlerInput) -> bool
        return is_request_type("LaunchRequest")(handler_input)

    def handle(self, handler_input):
        # type: (HandlerInput) -> Response
        speech_text = "Hi, you can now control the robot!"

        handler_input.response_builder.speak(speech_text).set_card(
            SimpleCard("Hello World", speech_text)).set_should_end_session(
            False)

        pub.get_logger().info("Launch request to control")

        return handler_input.response_builder.response

class DriveIntentHandler(AbstractRequestHandler):
    def can_handle(self, handler_input):
        # type: (HandlerInput) -> bool
        return is_intent_name("DriveIntent")(handler_input)

    def handle(self, handler_input):
        # type: (HandlerInput) -> Response
        speech_text = "Ok, I'm moving"

        handler_input.response_builder.speak(speech_text).set_card(
            SimpleCard("Drive", speech_text)).set_should_end_session(
            False)

        pub.get_logger().info("DriveIntent in action")

        return handler_input.response_builder.response

class StopIntentHandler(AbstractRequestHandler):
    def can_handle(self, handler_input):
        # type: (HandlerInput) -> bool
        return is_intent_name("AMAZON.CancelIntent")(handler_input) or is_intent_name("AMAZON.StopIntent")(handler_input)

    def handle(self, handler_input):
        # type: (HandlerInput) -> Response
        speech_text = "ending control"

        handler_input.response_builder.speak(speech_text).set_card(
            SimpleCard("End", speech_text)).set_should_end_session(
            True)
        
        pub.get_logger().info("Request to end control")

        return handler_input.response_builder.response

class PauseIntentHandler(AbstractRequestHandler):
    def can_handle(self, handler_input):
        # type: (HandlerInput) -> bool
        return is_intent_name("PauseIntent")(handler_input)

    def handle(self, handler_input):
        # type: (HandlerInput) -> Response
        speech_text = "stop moving"

        handler_input.response_builder.speak(speech_text).set_card(
            SimpleCard("stop moving", speech_text)).set_should_end_session(
            False)

        pub.get_logger().info("Request to stop")

        return handler_input.response_builder.response

class AllExceptionHandler(AbstractExceptionHandler):

    def can_handle(self, handler_input, exception):
        # type: (HandlerInput, Exception) -> bool
        return True

    def handle(self, handler_input, exception):
        # type: (HandlerInput, Exception) -> Response

        speech = "Hmm, I don't know that. Can you please say it again?"
        handler_input.response_builder.speak(speech).ask(speech)
        return handler_input.response_builder.response

app = Flask(__name__)
skill_builder = SkillBuilder()
skill_builder.add_request_handler(LaunchRequestHandler())
skill_builder.add_request_handler(DriveIntentHandler())
skill_builder.add_request_handler(PauseIntentHandler())
skill_builder.add_request_handler(StopIntentHandler())
skill_builder.add_exception_handler(AllExceptionHandler())

skill_adapter = SkillAdapter(skill=skill_builder.create(), skill_id=<YOUR-SKILL-ID>, app=app)

@app.route("/")
def invoke_skill():
    return skill_adapter.dispatch_request()

skill_adapter.register(app=app, route="/")


def main(args=None):
    app.run(port=<FLASK-APP-PORT>)


if __name__ == '__main__':
    main()
```
- insert correct `YOUR-SKILL-ID` from [alexa console](https://developer.amazon.com/alexa/console/ask) and `FLASK-APP-PORT` you used with ngrok
- create launch file
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    
    alexa_client = Node(
        package='voice_commands',
        executable='alexa_client',
        name='alexa_client',
        # Launch the node with root access (GPIO) in a shell
        # because I want to launch flask app on the port 80
        # if you use default 5000 port  - comment this line
        prefix=["sudo -E env \"PYTHONPATH=$PYTHONPATH\" \"LD_LIBRARY_PATH=$LD_LIBRARY_PATH\" \"PATH=$PATH\" \"USER=$USER\"  bash -c "],
        shell=True,
    )
    
    return LaunchDescription([
       alexa_client
    ])
```