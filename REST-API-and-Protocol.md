# A First Look at BacksideServletKS REST API and Protocol
**Note**: still in high-rate evolution, subject to change. This page subject to change!<br/>

## Token-Based
Core idea is that authentication leads to the return of a **token **created by the server. Client must store this token and return it on subsequent sessions with the server, up until logging out. The server creates a _Ticket_, a kind of credential object which is passed among the processes. That Ticket is cached locally for subsequent sessions, with the token serving as the Ticket's access key.<br/>
The system includes watching the user's IP which the client much submit.<br/>
## Protocol
The protocol entails a REST URL which includes:
1. application specifier, e.g. "admin/"
2. a JSON string which includes:
   * Verb
   * UserIdentity (on most POST operations)
   * Cargo (on most POST operations).<br/><br/>


### Example 1 Listing a Client's Users in the TopicMap
Some sample Javascript code:<br/><br/>
    self.getCoreQuery = function(verb, userId, userIP) {<br/>
        var query = {};<br/>
        query.verb = verb;<br/>
        query.uIP = userIP;<br/>
        query.uName = userId;<br/>
        return query;<br/>
    };<br/><br/>
followed by the remaining details:<br/><br/>
    self.listUsers = function (start, count, userId, userIP, responseFunction) {<br/>
        var result = [],<br/>
            query = self.getCoreQuery('ListUsers', userId, userIP);<br/>
            urx = 'tm/';<br/>
        query.from = '0';<br/>
        query.count = '-1';<br/>
        doGet(urx + JSON.stringify(query), configService, function (err, response) {<br/>
            console.log("ListUsers " + err + " | " + response);<br/>
            if (response !== null) {<br/>
                var cargo = response.cargo;<br/>
                console.log(JSON.stringify(cargo));<br/>
                result = cargo;<br/>
                //[{"crDt":"2015-07-23T12:48:26-07:00","trCl":["UserType"],"crtr":"SystemUser",<br/>
                //"lox":"jackpark","sIco":"/images/person_sm.png","isPrv":"false","_ver":"1437680906846",<br/>
                // "lEdDt":"2015-07-23T12:48:26-07:00","details":[""],"label":["Jack Park"],<br/>
                //"lIco":"/images/person.png","inOf":"UserType"}]<br/>
            }<br/>
            return responseFunction(result);<br/>
        });<br/>
    };<br/><br/>
In that example, there is no cargo section, just the raw parameters necessary to ask for a list of topics known to the topicmap to be of UserType, in a range from 0 to -1, where -1 means _send everything_.<br/>