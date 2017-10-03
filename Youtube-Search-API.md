Into one of the lectures, Stephen shows us how to use Youtube Search API. 

To do that, you will need:

* Credential Key - because Youtube want to know who is searching in its database
* Youtube API Dependency

CREDENTIALS

1. Go to https://console.developers.google.com - _you must have a google account_;
2. Search for **API & Services** - _remember, they usually change its menu structure_;
3. Performs a search into its APIs for _**YouTube Data API v3.**_ and click on it;
4. Click on ENABLE button;
5. Then, go until **Credentials** and then **Create Credential**. 
6. Choose **API Key**
7. Copy this Key (this hash). It will be used into your code. You can find it searching for **API_KEY** into our code. 

Youtube API Dependency

1. Into terminal, go to your project folder and type: **$ npm install --save youtube-api-search**
2. It is done! Npm will install the youtube-api-search into your project and the command **--save** will add this dependency into your **package.json** file, setting this dependency into your project. 
