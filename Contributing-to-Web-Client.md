If you're planning to contribute only to Web Client and don't wanna go through the hassle of setting up the backend you can tell the web client to use our remote dev API `api-dev.manshar.com`.

After installing the Web Client as following.
```sh
cd web-client

sudo gem install sass

npm install

bower install
```

Run 

```sh
grunt serve --api-host=api-dev.manshar.com
```

This will launch your local instance of web-client but it would be communicating with a remote backend instance. We might cleanup the remote backend dev instance every once in awhile, don't use it to store permanent data.