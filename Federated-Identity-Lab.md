## Creating an Oauth Application
* Go to Settings > Developer Settings > Oauth Apps > New App to create a new oauth app
* Set the Application name
* Set the Homepage URL to https://127.0.0.1:5000
* Set the Authorization callback URL https://127.0.0.1:5000/callback
* Make note of the Client ID and Generate the Client Secret
* Save the Client Secret somewhere safe

## Set up app to run locally
* Clone this [Git Repository](https://github.com/aaronleach26/Tech-Journal)
* Add a creds.json to the /Tech-Journal/SEC440/oauth/source directory
```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}

```
* Replace potato with the client id from the oauth app
* Replace carrot with the client secret generated from the oauth app

## Running app
* Install the necessary packages
```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.8-venv
```
* Use pip to install python package virtualenv  

`pip3 install virtualenvwrapper`
* Create and use virtual environment  
```
python3 -m venv venv
source venv/bin/activate
```
* Install wheel using pip  
`pip3 install wheel`
* Install requirements  
`pip3 install -r requirements.txt`
* Run the app
`python3 app.py`

## Set up and run app on AWS
* Generate a new oauth app with and record the new client secret
* Set the homepage URL and callback URL to the public IP of the AWS instance
* Repeat the following steps above
* Make sure to use correct oauth creds in the creds.json file

## Other Resources
* [[Federated Identity Lab Reflection]]