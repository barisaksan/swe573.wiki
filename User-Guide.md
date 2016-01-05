# Introduction

AccessibleCity Android App can be used to report accessibility violations in cities. The system has three main components: an Android application, a REST API handled by a Java based server and a object database powered by MongoDB.

# AccessibleCity Android App

## Configuration

**values/accessible_city_settings.xml** file has 2 configuration items needed for the application:  
* **accessible_city_server:** This item should point to the REST server of Accessible City application.
* **google_maps_key:** This item should have a valid Google Maps API key in order.

# AccessibleCity REST Server

## Configuration

The server code is bundled in a war file. The war file should be deployed in a Tomcat server.
The server has a configuration file named **config.ini**. This file has configures the database connection. Three items in the config file should point to the MongoDB database: [database]
* **host:** database host
* **port:** database port
* **name:** database name

# AccessibleCity Database

## Configuration

MongoDB server uses a config file to set these values:
* **dbpath:** stores data here
* **logpath:** all logs go here

The database is at first empty and the database is filled by AccessibleCity application in time. If test data is needed, MongoDB can be use the .bson files stored in mongodb/dump/access path of the project and fill with demo data.
Use **mongorestore** command to restore demo data.

# Usage

While MongoDB and Tomcat server is configured and running and also the Android application is correctly configured, start the Android application AccessibleCity.