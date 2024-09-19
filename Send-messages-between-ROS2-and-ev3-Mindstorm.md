### On PC
- install `mosquitto` broker with 
```
sudo apt-get install mosquitto
```
- edit its configuration (`/etc/mosquitto/conf.d/mosquitto.conf`), so it will be possible to connect from remote hosts (robots, etc.)
```
allow_anonymous true
listener 1883
```
- restart `mosquitto` with 
```
sudo service mosquitto restart
```
- install [ROS2 mqtt_client](https://github.com/ika-rwth-aachen/mqtt_client)
- create a `bridge.params.yaml` file
```yaml
/**/*:
  ros__parameters:
    broker:
      host: localhost
      port: 1883
    bridge:
      ros2mqtt:
        ros_topics:
          - /ping/primitive
        /ping/primitive:
          mqtt_topic: pingpong/primitive
          primitive: true
          ros_type: std_msgs/msg/String
          advanced:
            ros:
              queue_size: 10
              qos:
                durability: auto
                reliability: auto
      mqtt2ros:
        mqtt_topics:
          - pingpong/primitive
        pingpong/primitive:
          ros_topic: /pong/primitive
          primitive: true
          ros_type: std_msgs/msg/String
          advanced:
            ros:
              queue_size: 10
              qos:
                durability: transient_local
                reliability: reliable
```
- add `launch.py` file:
```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
import launch_ros.actions


from launch.actions import IncludeLaunchDescription
from launch_xml.launch_description_sources import XMLLaunchDescriptionSource


def generate_launch_description():
    # instead of mqtt_communication use a package name
    # where your config is stored
    config_dir = get_package_share_directory('mqtt_communication')
    config = os.path.join(config_dir, 'config', 'bridge.params.yaml')
    # include xml launch file
    launch_include = IncludeLaunchDescription(
        XMLLaunchDescriptionSource(
            os.path.join(
                get_package_share_directory("mqtt_client"),
                "launch/standalone.launch.ros2.xml",
            )
        ),
        launch_arguments={
            'params_file': config
        }.items()
    )

    return LaunchDescription([launch_include])
```
- launch this and open another terminal window:
```
ros2 topic pub /ping/primitive std_msgs/msg/String "{data: '42'}"

#or

mosquitto_pub -h localhost -t "pingpong/primitive" --repeat 5 --repeat-delay 1 -m '65 45'
```

### On the robot
- install libraries
```
sudo apt-get install python3-pip
sudo pip3 install paho-mqtt
```
- create simple `main.py`
```python
#!/usr/bin/env python3

import os
import paho.mqtt.client as mqtt

if __name__ == '__main__':
     
    # set large letters on ev3 display
    os.system('setfont Lat15-TerminusBold14')
    
    # MQTT subscriber functions
    def on_connect(client, userdata, flags, rc):
        """
        connect to the MQTT client and subscribe to a topic

        Args:
            client (Client) - the client instance for this callback
            userdata - the private user data
            connect_flags (ConnectFlags) - the flags for this connection
            reason_code (ReasonCode) - the connection reason code received from the broken
        """
        print("Connected with result code "+str(rc))
        client.subscribe('pingpong/primitive')

    def on_message(client, userdata, msg):
        """
        recieve `cmd_vel` message and 
        move the robot accordingly

        Args:
            client (Client) - the client instance for this callback
            userdata - the private user data
            message (MQTTMessage) - the received message
        """
        if msg.payload.decode() == 'q':
            client.disconnect()
            print('turning off')
        else:
            speed, steer = msg.payload.decode().split(' ')
            if steer == '0' and speed == '0':
                print('stopping')
            else:
                print(msg.payload.decode())

    # create and run MQTT client to receive messages
    client = mqtt.Client()
    # connect(broker_ip, port, keep_alive)
    # broker_ip is your pc ip for robot
    client.connect('10.42.1.2', 1883, 60)

    client.on_connect = on_connect
    client.on_message = on_message

    client.loop_forever()
```
- run this code on a robot through ssh - on the robots' screen you should see texts '42' and '65 45'.

> Alternative way is to control robot directly using [RPyC_](https://ev3dev-lang.readthedocs.io/projects/python-ev3dev/en/ev3dev-stretch/rpyc.html) 