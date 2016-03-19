## Deploying Manshar

Currently Manshar is setup and deployed with 3 separate Heroku apps. To start deploying make sure to create three [heroku apps](http://dashboard.heroku.com/apps). For example, let’s assume you want to call your platform *HalaArab*, you can name your three instances as following: **hala-arab-web**, **hala-arab-backend**, **hala-arab-workers**.

### Initial Setup

* [Install Heroku Toolbelt and Login to your Heroku Account locally](https://toolbelt.heroku.com/)
* [Clone Manshar Repo Locally](http://github.com/manshar/manshar) or [Download Master Zipfile](https://github.com/manshar/manshar/archive/master.zip)
* cd in manshar/ directory
* Run the deploy command:
```sh
./utils/deploy.sh -n hala-arab -cdn mycdn.cloudfront.net
```
* Go to hala-arab-web.herokuapp.com
* You might need to setup environment variables to get file uploads and email notifications to work. Checkout Environment Variables section for more details.

### Web Client

Manshar web client encapsulates all the HTML, CSS and Javascript that is served to the user to run the actual web application. The server we’re using currently is a Node.js Express server.

* [www.manshar.com](http://www.manshar.com) is the production public-facing web client for Manshar
* [staging.manshar.com](http://staging.manshar.com) is the staging public-facing web client for Manshar

### Backend

Manshar backend exposes the different APIs endpoints for the web client to consume. The backend also communicate with the database and persist and retrieve the data. The backend communicates with a Redis instance to add new tasks for the workers to perform.

* [api.manshar.com](http://api.manshar.com) is the production public-facing backend for Manshar
* [api-staging.manshar.com](http://api-staging.manshar.com) is the staging public-facing backend for Manshar
* [api-dev.manshar.com](http://api-dev.manshar.com) is a developer instance developers to use for developing web client.

### Workers

Workers monitor the redis instance for any incoming tasks in the queues and perform tasks that the backend requested, workers are responsible for:

* Recalculating Article(s) Popularity
* Sending Email Notifications

## Services

Manshar depends on many external and third party apps and services to work well. The following is a short description of each service, its usage in Manshar and what you need to set up in order to have a fully functionally Manshar instance.

### Amazon CloudFront

Manshar depends on CloudFront as a CDN - Content Delivery Network. This helps deliver static content and images to users across the world as fast as possible and allows heavy caching on the network, this takes a lot of load off Manshar’s servers.

You’d need to set up two distribution channels in CloudFront (or any CDN you decide to use) one for backend (for distributing images) and another for client (for static assets - js, css).

Once you create these two you’ll need to do two things.


For Images (backend) CDN you’d need to update an Environment Variable on your Backend Heroku app - See CDN_DOMAIN in the Env Variables Backend table below for more details.

For Static Assets (frontend) you’d need to build your Web Client and pass the CDN distribution domain you created for it.

```sh
gulp build:production --cdn-base=mycdndomain.cloudfront.com
```

This will make sure your web client knows where to serve the static assets from. If you don’t provide --cdn-base flag when building your web client your static assets will still be server from your web client server but won’t be cached in a CDN. It’s recommended to use a CDN to optimize your app for faster delivery.

### Amazon S3

Manshar uses S3 to store and serve user uploaded images. You’d need to create an Amazon Developer Key and an S3 Bucket and set their perspective Environment Variables in tables below.

### Prerender.io

Manshar depends heavily on Javascript and Ajax requests to render the articles, if you don’t setup a prerender.io service, search engins might not be able to crawl your articles and social networks might not be able to show thumbnails and show title and snippets of the article. You’d need to setup the prerender token environment variable for the web client as in the table below.

### Facebook App

To allow users to login and register to your Manshar instance using their Facebook account you need to create a [Facebook App](https://developers.facebook.com/apps/) and setup the proper environment variables in the backend.

### Google Client

To allow users to login and register to your Manshar instance using their Google account you need to create a [Google Developer Project](https://console.developers.google.com/project) and create OAuth Client and setup the proper environment variables in the backend.

## Apps Env Variables

### Web Client

<table>
  <tr>
    <td>Variable Name</td>
    <td>Explanation</td>
  </tr>
  <tr>
    <td>PRERENDER_TOKEN</td>
    <td>If you’d like to set a prerender.io service to pre-render your pages and make them available for Search Engins Crawlers and Social Crawlers.</td>
  </tr>
</table>


### Backend & Workers

<table>
  <tr>
    <td>Variable Name</td>
    <td>Value Examples</td>
    <td>Explanation</td>
  </tr>
  <tr>
    <td>API_HOST</td>
    <td>api.manshar.com<br/>

api-staging.manshar.com<br/>

my-manshar-backend.herokuapp.com</td>
    <td>This points to the hostname where you deployed your Manshar Backend instance. This is used in the backend app for multiple things including:<br/>
<ul>
<li>Mailer host
<li>Image uploads host
<li>OAuth options authentications (Facebook and Google)
</ul></td>
  </tr>
  <tr>
    <td>WEB_CLIENT_HOST</td>
    <td>www.manshar.com<br/>

staging.manshar.com<br/>

my-manshar-web.herokuapp.com</td>
    <td>Points to the hostname where you deployed your Manshar web client.<br/>
<ul><li>Email notifications URLs
<li>CORS - Cross Origin Requests - important</ul>

Your web client won’t be able to make AJAX requests to your backend if this var is not set with the correct value</td>
  </tr>
  <tr>
    <td>AWS_ACCESS_KEY_ID</td>
    <td>Alphanumeric String</td>
    <td>This (with AWS_SECRET_ACCESS_KEY) is to allow your backend to make requests to Amazon Web Services - like storing and retrieving images from your S3 bucket (see S3_BUCKET_NAME)</td>
  </tr>
  <tr>
    <td>AWS_SECRET_ACCESS_KEY</td>
    <td>Large Alphanumeric String</td>
    <td>See above.</td>
  </tr>
  <tr>
    <td>CDN_DOMAIN</td>
    <td>d99i59nprl6t1.cloudfront.net</td>
    <td>The CDN domain to use when fetching image resources to cache with.<br/>

Manshar uses Amazon CloudFront but you should be able to use any CDN with similar approach to CloudFront.<br/>

This is used to cache and deliver images quickly to the user.</td>
  </tr>
  <tr>
    <td>DATABASE_URL</td>
    <td>postgres://username:password@<br/>host:port/database</td>
    <td>This is a link to your database - Heroku sets this for you.</td>
  </tr>
  <tr>
    <td>DEFAULT_AVATAR</td>
    <td>public/images/default-avatar.png</td>
    <td>URL or path to the default avatar used in the platform.</td>
  </tr>
  <tr>
    <td>DEFAULT_FROM_EMAIL</td>
    <td>manshar-noreply@manshar.com</td>
    <td>The default from email for sending email notifications</td>
  </tr>
  <tr>
    <td>DRAGONFLY_SECRET</td>
    <td>128 alphanumeric string</td>
    <td>Used by dragonfly to generate unique sha hashes to protect image URLs</td>
  </tr>
  <tr>
    <td>FACEBOOK_KEY</td>
    <td>Facebook Developer App Key</td>
    <td>Used by Facebook OAuth Login option</td>
  </tr>
  <tr>
    <td>FACEBOOK_SECRET</td>
    <td>Facebook Developer App Secret</td>
    <td></td>
  </tr>
  <tr>
    <td>GPLUS_KEY</td>
    <td>Google Client Key</td>
    <td>Used by Google OAuth Login option</td>
  </tr>
  <tr>
    <td>GPLUS_SECRET</td>
    <td>Google Client Secret</td>
    <td></td>
  </tr>
  <tr>
    <td>REDIS_PROVIDER</td>
    <td>REDISTOGO_URL<br/><br/>

(This is set automatically when you install the Redis To Go plugin for Heroku)</td>
    <td>Manshar uses a Redis service for workers queues management<br/><br/>

We use Redis To Go addon which can be added from Heroku plugins market.<br/><br/>

You’re free to use different service.</td>
  </tr>
  <tr>
    <td>REDISTOGO_URL</td>
    <td>redis://username:password@host:port/<br/><br/>

(This is set automatically when you install the Redis To Go plugin for Heroku)</td>
    <td>The redis instance URL with username and password.</td>
  </tr>
  <tr>
    <td>S3_BUCKET_NAME</td>
    <td>manshar

my-s3bucket-name</td>
    <td>Name of the Amazon S3 bucket to upload the images to</td>
  </tr>
  <tr>
    <td>SECRET_TOKEN</td>
    <td>128 Alphanumeric string</td>
    <td>Secret string to encrypt passwords with</td>
  </tr>
  <tr>
    <td>SMTP_DOMAIN</td>
    <td>mg.manshar.com<br/><br/>

mail.google.com</td>
    <td>The SMTP server configuration to use for sending app emails (notifications emails, confirmation emails, reset password...etc)<br/><br/>

Manshar currently uses Mailgun.com service but you could use any service you prefer - We started with a Gmail username at first.</td>
  </tr>
  <tr>
    <td>SMTP_HOSTNAME</td>
    <td>smtp.mailgun.org<br/><br/>

mail.google.com</td>
    <td></td>
  </tr>
  <tr>
    <td>SMTP_PASSWORD</td>
    <td>Password for the SMTP server</td>
    <td></td>
  </tr>
  <tr>
    <td>SMTP_USERNAME</td>
    <td>username@mg.manshar.com<br/><br/>
mygmail@gmail.com</td>
    <td></td>
  </tr>
  <tr>
    <td>CORS_ORIGINS</td>
    <td>*<br/><br/>
some.domain.com</td>
    <td>If you want the CORS origins header to be different than WEB_CLIENT_HOST</td>
  </tr>
</table>
