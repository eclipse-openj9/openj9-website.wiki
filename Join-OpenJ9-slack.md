# OpenJ9 slackin service application setup

To automate the slack invitations to the OpenJ9 channel, we are using **/rauchg/slackin** running on the Now
cloud service. This requires:

- Generating an API token for the Slack channel
- Setting up Google reCAPTCHA to prevent abuse
- Setting up an app instance on Now that hosts the invitation service, with ReCAPTCHA
- Setting up a page on the website that pulls in the app instance via an iframe

## Generating a legacy token for the Slack API

- Navigate to the following URL when signed in as the slack owner that you want to send the invites (openj9.bot@gmail.com): https://api.slack.com/custom-integrations/legacy-tokens
- In the **Legacy Token Generator page**, click on the **Create token** button that is next to the Eclipse OpenJ9 workspace.
- Store the secret key for use in the set up.

## Re-Captcha setup

- To create the keys for reCaptcha, navigate to the following URL: https://www.google.com/recaptcha/admin#list
- Add a label to describe the key. E.g. OpenJ9 slackin
- Select reCAPTCHA V2
- Click register
- Record the site and secret values provided

## Now setup

This part of the process should be done on a Linux system. The following packages are required:

```
apt install nodejs-legacy
apt install npm
npm install -g now
```
On the command line run:

`now rauchg/slackin`

When prompted, enter values for the following:

- Slack token for owner openj9.bot
- Domain (openj9)
- reCAPTCHA secret
- Site key

When `now` completes, you are given the slackin URL. E.g. https://slackin-ozuyyvpmac.now.sh

Navigate to the URL.

Initially the reCAPTCHA won't work as you need to add this slackin URL into the configuration.

- Go back to the reCAPTCHA URL: https://www.google.com/recaptcha/admin#list
- Edit your config to add the slackin URL to the **Domain**.

To view the instance, go to https://zeit.co/ and login as openj9.bot@gmail.com. You don't need to
supply a password as a verification text is sent via email.

When logged in, look at "instances", select the URL and you can see the "state".

You can look at logs, or remove instances from the Linux command line where you installed `now`.

To remove an instance, run: `now rm {URL}`

To see what else you can do, refer to the Now cli reference here: https://zeit.co/docs/features/now-cli

## Page setup

Embed the Slackin URL in an iframe within a page.