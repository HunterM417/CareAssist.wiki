## Background
Our [initial design](https://github.com/HunterM417/CareAssist/wiki/Design-Documentation) was not meant to be used as an independent API, but could be altered into one.  Below we will describe what are some useful pieces for extending our project, and what pieces might be valuable in a CareAssist powered API.

## Web Interface
The Web Interface is effectively a data visualization tool for our Wearable Interface.  While the interface is not necessarily too tightly coupled with the data itself, the watch data's format is a relatively standard piece consisting of: 

1. UUID
2. Data Type (HeartRate / Location / Accelerometer)
3. Value

This could be easily changed, but the data would need to be reformatted on each side of the database.

## Wearable
The Wearable is an implementation of a web POST requester for very specific pieces of data coming from the WearOS API, and potentially the Polar M600 API in a future extension of work.