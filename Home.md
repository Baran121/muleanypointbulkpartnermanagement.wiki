Using this tool, 
1. you can create client applications in Mulesoft Anypoint platform in bulk. 
2. and give access to the APIs you want.

Input format
1. This tool expectes Any point username and password
2. json format

`{
  "applications": [
    "my-partner-moto"
  ],
  "apis": [
    "my-apps-api"
  ],
  "environment": "QA"
}`

How to run this tool
1. Download node js and install in your windows machine 
2. Download and run route.js file using this command "node route.js"
3. feed your anypoint username, password and json input file and press provision button.




Upcoming features on bulkpartnermanagement wiki!
1. Create a page to export Client Id and Secret Key for all users in a Excel Sheet.
2. Instead of entering json message, list out the APIs for user to select the APIs.

