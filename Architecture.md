# Preface

Everything under h2 headings are subject to change.

# Microservices

There are three microservices:

* streamlet
* streamctl
* frontend

All three of these microservices work together as described under their sections.

## streamlet

A _streamlet_ is a containerized service. It has three ports exposed:

* streamlet api
* some port for an rtmp for input
* another port for rtmp output

A streamlet has two mechanisms:

* rtmp-relay
* streamwatch

On start, the streamlet will generate metadata and store it in a document database.

### API

Will be used to communicate metadata.  The metadata will contain information about the streamlet.

### rtmp-relay

rtmp-relay executes three steps:

1. Reads the rtmp data on the input port
1. Does operations on the stream if necessary (i.e. transcoding)
1. Publishes the rtmp stream to the output port 

### streamwatch

Simply monitors rtmp-relay for any activity.  If there is no activity for a configurable amount of time, streamwatch shuts down the streamlet.

### Metadata

There is some metadata that is associated with the streamlet:

* IP address on the NAT the streamlet is running on
* The key 

## streamctl

streamctl will have an api exposed that will allow

* streamlets to be launched through a container service
* specific streamlets to be forcibly stopped

### Launching streamlets

The streamlet will not be launched without the following information is not provided to the api call:

* Stream key

The name of the launched streamlet will have the stream key incorporated into it to help identify it.

## frontend

frontend is what the application user will see from their web browser.  There are a few endpoints.  From the user's perspective, those endpoints will allow them to

* create a stream
* view a stream
* publish to a stream
* other endpoints for a user interface

### Create a stream

The user can create a stream that they can publish to.  It does a series of steps:

1. Randomly generates a _stream key_.  This key will help build two paths: one for publishing the stream to and one for viewing the stream.
1. Instructs streamctl to launch a streamlet.
1. Generates streamlet metadata and stores it in a document database.

### View a stream

The user can view a stream that is already created.  What endpoint is chosen, the path of the endpoint should incorporate the stream key.  The rtmp data from the corresponding streamlet is accessible here.

When this endpoint is accessed, the following steps are performed:

* Using the given stream key, pull the NAT IP from the document store.
* Connects to the corresponding streamlet based off the IP retrieves from the document store.
* Publishes the data retrieved from the streamlet to the endpoint.

### Publish to a stream

Through this endpoint (which also incorporates the stream key into its path), the user can publish their rtmp stream here.  There is no authentication required to publish.

### User interface endpoints

All of these endpoints should be abstracted away to allow a user interface to interact with them.