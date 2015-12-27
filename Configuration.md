# Configuring BacksideServletKS
## Big Picture
There are these components to deal with:<br/>
1. BacksideServletKS<br/>
2. ElasticSearch<br/>
3. Various configuration settings<br/>

At the highest level:<br/>
1. Configure and boot ElasticSearch<br/>
2. Configure and boot BacksideServletKS<br/>

## ElasticSearch
For simplicity, consider these points:<br/>
* ElasticSearch can be booted right out of the box. This means that you can install it wherever you like, then from the /bin directory, "elasticsearch" or "sudo ./elasticsearch". <br/>
* In the overall scheme of things, keep this in mind:<br/>
**ElasticSearch is not authentication protected.**<br/>
It is wise to run it on its own server on a LAN which is not exposed to the internet.

## BacksideServletKS
(note: we substitute ( and ) for left and right XML characters)<br/>
This platform has a number of different configuration values to be set, and those settings are found in various files in the /config directory. Below, we only describe those values which **must **be changed.<br/>
### config-props.xml  (setting up the server)
* Location of the user database<br/>
(parameter name="UserDatabasePath" value="c:/data/backside/" /) <!-- CHANGEME --><br/>
(parameter name="InviteDatabase" value="backsideinvites" /) <!-- CHANGEME --><br/>
* Definition of this server<br/>
(parameter name="ServerURL" value="localhost" /)  <!--  probably leave alone --><br/>
(parameter name="ServerPort" value="8080" /) <!-- ??? CHANGEME if necessary--><br/>
* Default Administrator Credentials<br/>
(parameter name="DefaultAdminEmail" value="changeMe@changeMe.org" /)<br/>
(parameter name="DefaultAdminPwd" value="changeMe2!" /)<br/>
NOTE: default admin credentials allow the portal owner to gain access to administrator functions which include the ability to make any new user at the portal an administrator.<br/>

### provider-config.xml (setting up, mostly, ElasticSearch visibility to the system)
* Pointing to ElasticSearch servers:<br/>
(list name="Clusters")<br/>
  (parameter name="localhost" value="9200" /)<br/>
(/list)<br/>
NOTE: this setting is for a single ElasticSearch instance running on the same computer as the server. "Name" will change to the IP address of the installed ElasticSearch server, e.g. 10.1.10.89<br/>
If a cluster of ElasticSearch servers is defined, add similar parameter lines to the list object.<br/>
* Defining indexes for ElasticSearch<br/>
(list name="IndexNames")<br/>
  (parameter name="topics" value = "mappings.json" /)<br/>
(/list)<br/>
NOTE: "name" is the actual name of the index in ElasticSearch. Here, we define a single index, for the topic map.  As more applications are added to the platform, they can have their own indexes defined here.<br/>
"value" is the name of a JSON file which defines the properties of the given index. Each defined index must have a mappings file defined, though some indexes can share the same mappings.<br/>