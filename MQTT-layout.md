# Routes

An oversight of all MQTT routes with description

* data - JSON string of values associated to a string identifier

# Subscribing

The Website gets its data through the MQTT protocol: it connects to a MQTT broker and subscribes to the relevant tag. If a message is received on this tag it will try to parse and commit this to the database.

How this is achieved in the current setup is that the python script [MqttDataHandler.py](https://github.com/SenneDrent/Hi-Horizon_telemetry_dashboard2/blob/main/MqttDataHandler.py) runs constantly in the background to Listen to the broker. If a message is received it will convert this from a JSON string to column names and the value it should have in this new row. If this JSON message has column names that are not defined in the table or if the message is missing column names from its message it should will still commit the values that are valid.

# Publishing

The Website does not have to publish messages yet