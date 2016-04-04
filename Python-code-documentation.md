When you are planning on customizing the example to suit your use-case, some basic knowledge of Flask is recommended. Please read the Flask documentation: http://flask.pocoo.org/docs/0.10/quickstart/

There are 3 python files used:
__init__.py
config.py
sparqlInterface.py

__init__.py
This is the main file, which contains the different possible vxml/html files that can be requested. 
For the functions of requesting offers of a product and posting an offer, the user input is sent back to the function through HTTP GET. This is an easy way of sending information, and also makes it easier to debug, by accessing the VXML files through a browser.
config.py
Contains some configuration variables, and also handles the language support.
sparqlInterface.py
Contains methods for accessing and updating the triple store through SPARQL queries.
Templates
audiofiles.html
Template for checking the status of necessary audio files.
language.vxml
Template to give the user a choice of language to use. Plays back the language choices in the respective language. When a choice is made, the user is sent to language.vxml, with the language as a parameter (HTTP GET).
main.vxml
Gives a menu from menu.vxml, but with a welcome message played back first.
menu.vxml
Gives the user a menu of choices. When a choice is made, the user is sent to the corresponding URL.
message.vxml
Plays back a message, and forwards the user to the provided URL.
placeProductOffer.vxml
Asks the user to enter the necessary fields to place a product offer. When everything is filled, it redirects the user to the same URL, but with the inputs as parameters (HTTP GET).
result.vxml
Plays back a matrix of results, then forwards the user. 
vxmlLayout.vxml
The basic VXML layout, used in all other templates.