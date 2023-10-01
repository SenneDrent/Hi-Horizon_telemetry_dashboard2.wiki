# Listening

The Website gets its data through the MQTT protocol: it listens from a broker and tries to add all the relevant data to the database.

How this is achieved in the current setup is that the python script [MqttDataHandler.py](https://github.com/SenneDrent/Hi-Horizon_telemetry_dashboard2/blob/main/MqttDataHandler.py) runs constantly in the background to Listen to the broker.