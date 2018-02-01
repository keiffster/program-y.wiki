## Multiple Clients
Program-y now ships with a wide range of client types, including
* Web Chat
* Facebook
* Telegram
* Twitter
* XMPP
* REST
* Socket
* Console

It would be very inefficient to load the same grammar multiples times for each client, so this page describes how to set up a single grammar and then configure a number of bots to use the same grammar. This provides a number of benefits
* Reduced the load on the server as the grammar is only loaded once
* Allows new clients to be added without taking down the core server
* Allows clients to be distributed over multiple servers for performance

## Overview
In summary, at the core of this solution is the use of the REST client. This client loads the entire grammar and is used to answer all questions. Through the use of `<sraix>` tag, all other clients have a single grammar which passes ALL questions to the REST service and displayed the returned answer. The only grammar processing each client then has to do is startup, shutdown and error handling if the REST service is unavailable.

## SRAIX Tag
