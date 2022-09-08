# Deploying

AyahBot is an open-source discord bot. Being an open-source one, you can easily deploy a private instance or use it to test locally. You can find deployment guide in this page

## Prequisites

- NodeJS v17 (Almost Minimum, Recommended: Node v18)
- 512 MB Ram (Minimum, Otherwise you won't be able to install the packages)

## Steps

- Clone the repo: `git clone https://github.com/AyahBot-Dev/AyahBot-Discord`
- Install all the packages: `yarn install` or `npm install` or `pnpm install`
- If its a production instance, make sure to run `tsc` command and cd into that dir and copy `package.json` and `ecosystem.config.cjs` and `.env.example` into that dir and run `yarn install --production` or `npm install --omit-dev` or `pnpm install --prod` in the production dir
- AyahBot uses Firebase Realtime Database for storing user data. So, you must create a Firebase Realtime Database for this purpose. After that, get the serviceAccount.json file from the settings.
- Copy `.env.example` and save it as `.env`
- You will need to fill the `.env` up. Here are some short meanings:

```env
NODE_ENV= /* The environment for the bot, note that if you can use `production` only in the transpiled folder. */
TOKEN= /* Discord Bot Token */
TZ= /* Server Timezone */
OWNER_ID= /* Owner ID, needed for owner-only commands */
SERVER_ID= /* Optional, Immediately updates slash commands for a server first */
SENDER_MAIL= /* Sender email address for error notifications */
RECEIVER_MAIL= /* Email receiver for error messages */
APP_PASSWORD= /* Google app password specifically for the sender mail, note that you can use smtp passowrd here also */
DATABASE_URL= /* Database URL from serviceAccount.json */
PROJECT_ID= /* Project ID from serviceAccount.json */
PRIVATE_KEY_ID= /* Private Key ID from serviceAccount.json */
PRIVATE_KEY= /* Private Key from serviceAccount.json */
CLIENT_EMAIL= /* Client Email from serviceAccount.json */
CLIENT_ID= /* Client ID from serviceAccount.json */
AUTH_URI= /* Auth URI from serviceAccount.json */
TOKEN_URI= /* Token URI from serviceAccount.json */
AUTH_CERT= /* Auth Cert from serviceAccount.json */
CLIENT_CERT= /* Client Cert from serviceAccount.json */
```

- **Note that you can use `production` as value for NODE_ENV only in a transpiled JS folder, otherwise you will get `Import statements can only be used inside a module` errors**
- If you are done with setting these up, you can just run any of the following commands based on your purpose:

```
yarn start // for production
npm run start // for production
pnpm run start // for production
node -r dotenv/config index.js // for production
pm2 start ecosystem.config.cjs --time // for production

yarn dev // for development
npm run dev // for development
pnpm run dev // for development
tsm -r dotenv/config index.ts // for development
```

- If you find any bug or any suggestion, please open an issue

If you have any other queries regarding these, please don't hesitate to contact us at [the.official.ayahbot@gmail.com](mailto:the.official.ayahbot@gmail.com) or send us messagesat our Discord ID (AyahBot-Dev#9646)
