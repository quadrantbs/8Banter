# 8Banter

Create memes, browse other people’s posts, and join the discussion in the comments.

## How it fits together

- [Express routes](routes/index.js) connect the landing page, users, memes, and comments.
- [EJS views](views) render registration, login, profile editing, and meme creation.
- [Sequelize models](models) represent users, bios, pictures, memes, tags, and comments. PostgreSQL stores the records.

## Run locally

1. Install Node.js, npm, and PostgreSQL. Run `npm ci` from the repository root.
2. Point the Sequelize development configuration at a disposable local database. Keep credentials out of Git.
3. Apply the [migrations](migrations) with Sequelize CLI against that database.
4. Start the Express app with `node app.js` and open [localhost:3000](http://localhost:3000/).

The interactive site depends on a running Node.js server and a database. GitHub Pages can only display the static project documentation.
