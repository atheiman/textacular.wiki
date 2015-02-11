The web app uses the [socket.io client](http://socket.io/docs/client-api/) to communicate with the server.

1.  Sign in with google plus - https://developers.google.com/+/web/signin/add-button

2.  Get google plus userId - https://developers.google.com/+/api/latest/people/get

    ```javascript
    // This sample assumes a client object has been created.
    // To learn more about creating a client, check out the starter:
    //  https://developers.google.com/+/quickstart/javascript
    var request = gapi.client.plus.people.get({
      'userId' : 'me'
    });
    
    request.execute(function(resp) {
      console.log('ID: ' + resp.id);
    });
    ```

3.  Open socket with [namespace](http://socket.io/docs/rooms-and-namespaces/) `textacular.com/<userId>`. There needs to be a check serverside that the user is actually authenticated with that userId, otherwise anyone can text to a phone by just opening up the console and running `socket = io('textacular.com/<stolenId>')`

    ```javascript
    var socket = io('textacular.com/' + userId);
    ```