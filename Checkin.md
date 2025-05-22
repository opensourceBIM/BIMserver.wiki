# Introduction

Checkin is the term used to upload complete models to a BIMserver. Because there are several ways to do it, and because it might not be very intuitive this page intends to clarify a few things.


# Using the service interface

The usual way would be to call the [checkin method](https://github.com/opensourceBIM/BIMserver/blob/master/PluginBase/src/org/bimserver/shared/interfaces/ServiceInterface.java#L534-L553) on the ServiceInterface. Just look at the documentation for the method. It will return a `topicId`/`checkinId`, of which the use is explained [here](#TopicId).

When using JSON API, the data argument must be encoded in base64. While this method may not be the most efficient way to check in a file on BIMserver due to the encoding requirement, it remains the most consistent, as it follows the same structure as all other (300+) BIMserver calls.

Any immediate exception will be in the return message as well, just as all other calls to BIMserver. See section about exceptions in the [JSON API](JSON-API#exception) for the JSON interface.

# UploadServlet (/upload)

Due to the overhead associated with different implementations of the Service Interfaces (SOAP, PB, JSON) and the nature of the check-in method (which involves transferring large amounts of data, making streaming a more suitable approach), an alternative method is available.   

You can send a ``POST`` request to ``/upload`` via HTTP. The body should be encoded as form-data/multipart.  Below are the parameters that need to be included in the request body.

* token:              The token you are using, this is the token you get from calling login
* deserializerOid:    Id of the deserializer you want to use
* comment:            A comment for this checkin
* merge:              Whether to merge or not (not working properly, just keep it to false)
* poid:               Id of the project
* sync:               Whether to call this synchronous or not
* file:               The actual data of the file you are uploading, make sure this is the last field

The upload servlet will return a bit of json, the structure is:
```
{
  topicId: The topicId // Just like the one you get from calling ServiceInterface.checkin
}
```

If something goes wrong, it will return:
```
{
  exception: A message
}
```

# TopicId

In the past, the TopicId was also called CheckinId - both denote the same concept.

Get progress:
```
Bimsie1NotificationRegistryInterface.getProgress
{
topicId
}
```

This will return:
```
{
  state: "STARTED" | "DONE" | "NONE" | "AS_ERROR",
  stage: "Name of the stage",
  title: "Title",
  progress: Percentage
}
```

When something went wrong, e.g., the IFC file is supposedly invalid, the state will be "AS_ERROR". A description will be in the title field. The "stage" field contains a string describing the current stage of the process, which for example can be "Generating geometry...".

# Using notification
Register to be notified on a change in progress:
```
Bimsie1NotificationRegistryInterface.registerProgressHandler
{
topicId: topicId
endPointId: othis.server.endPointId
}
```

Read about [Endpoints](Endpoints) to learn how to acquire an endPointId.

When there is new progress, the ``Bimsie1NotificationInterface.progress`` method will be called on the client.
```
{
  topicId: "",
  state: The same state object that is being returned by the call to Bimsie1NotificationRegistryInterface.getProgress.
}
```

Don't forget to unregister:
```
Bimsie1NotificationRegistryInterface.unregisterProgressHandler
{
topicId: topicId
endPointId: othis.server.endPointId
}
```
