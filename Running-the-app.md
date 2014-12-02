#Running the app

### Running the backend
```sh
cd backend

rails s
```

### Running the web-client
```sh
cd web-client

grunt serve
```

### Run tests
Backend Tests
```sh
cd backend

rspec spec
```

Web-client tests
```sh
cd web-client

# This will also show you the test coverage
grunt test
```

If you want to dive deeper into the code coverage to see what is not covered, you can run the following command and go to (manshar/web-client/coverage/) folder and copy paste the folder name after the localhost:5555 that opened
```s
grunt coverage
```
You'll end up with something like: 
```s
localhost:5555/PhantomJS 1.9.2 (Mac OS X)
```