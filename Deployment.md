# Deployment
This outlines the general procedure for building and deploying the app. We will use webpack to build a static bundle and then deploy that bundle to S3, where it will be accessed via CloudFront.

## Build
Make sure all your environment variables are set
* `GOOGLE_MAPS_KEY`
* `RECAPTCHA_SECRET`
* `RECAPTCHA_SITE_KEY`
* `BLOCKTAP_TOKEN`
* `PUBLIC_PUSH_KEY`
* `MONERO_ADDRESS`
* `BASE_URL`
* `BLOCKTAP_URL`

Then build to output `bundle.js` and `sw.js` to the `/dist` directory
```
npm run build
```
After building, copy `index.html` into `/dist` - this will serve as our entry point.
Copy `favicon.ico` in `/dist` as well.

## Deploy to S3
### Preconfiguration
* Set up a bucket in AWS S3 
* Download `aws-cli`
* Configure IAM user with access to the bucket
* Generate credentials for that user and use them with the `aws-cli`

Sync `/dist` with S3
```
aws s3 sync ./dist s3://<`BUCKET_NAME`> --recursive
```

Lastly, you will need to configure CloudFront + Route 53 with that S3 bucket.
