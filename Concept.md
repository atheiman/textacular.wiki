So the basic idea is an app lives on a server (either node or python). The server facilitates communication between the mobile app and the browser.

1.  A user connects in the browser and signs in with google

1.  The server requests all messages from the mobile app

1.  The mobile app sends all threads to the server with recent messages

1.  The server sends all threads to the browser

1.  The browser populates the page with threads

1.  A message is sent from the browser to the server

1.  The server sends the message to the mobile app

1.  The mobile app sends the message

1.  The mobile app sends a success message to the server

1.  The server sends a success message to the browser

1.  The browser provides feedback that the message was successfully sent
