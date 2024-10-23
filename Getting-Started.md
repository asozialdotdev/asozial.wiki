# The basics

Currently, asozial has one repository in a organisation page in https://github.com/asozialdotdev. If you reading this wiki, probably you already have an invitation sent to your email to access the repo.

Before starting create a folder asozial within your code ****folder or similar. The -p in this command will create the code directory if has not yet been created.

```
$ mkdir -p ~/code/asozial
```

# Asozial App

## Downloading and Setup

Asozial app is located in the following [repository](https://github.com/asozialdotdev/asozial). If you don't have Github CLI already installed, we highly recommend to install it https://cli.github.com/

With Github CLI you can clone the repo in your machine by running the commands:

```
 # ~/code/asozial

 $ gh repo clone asozialdotdev/asozial
```

The app is divided in 2 main folders: backend and frontend. That means there are 3 different package.json files.

In your terminal, run the command

```
 # ~/code/asozial

 $ npm install
```

Following, let's do the same for both backend and frontend folders.

```
 # ~/code/asozial

 $ cd frontend && npm install
```

Run .. to get back to the outer folder and run the command:

```
 # ~/code/asozial

 $ cd backend && npm install
```

## Secrets and Environment

You should have access to the [Hashicorp](https://portal.cloud.hashicorp.com/) account through your personal email. In the Vault Secrets you'll find all environment variables.

In the backend folder, create a .env file, copy and paste the variables from Hashicorp into the file.

```
# asozial/backend/.env

MONGODB_URI=
SERVER_PORT=
JWT_TOKEN_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Similarly in the frontend folder, create a .env.local file, and paste the right variables in your project.

```
# asozial/frontend/.env.local

NEXT_PUBLIC_API_BASE_URL=
AUTH_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
MONGODB_URI=
```

## TypeScript

Both backend and frontend are coded in [TypeScript](https://www.typescriptlang.org/).

## Backend

asozial is built with Express.js for the backend. The logic to access the database through routes is stored in there.

## Frontend

For the frontend, the app is built with [Next.js 14](https://nextjs.org/) , a framework for [React](https://react.dev/), with many out of the box features.

[Tailwind](https://tailwindcss.com/) is the choice for CSS styles and [Shadcn](https://ui.shadcn.com/) for UI complements.

## Database

The database used in this project is MongoDB. It's necessary to have [MongoDB](https://www.mongodb.com/docs/manual/installation/) and [MongoDB Compass](https://www.mongodb.com/products/tools/compass) installed in your local machine.

## Deployment

The app has the backend deployed in [Railway](https://railway.app/) and the frontend in [Vercel](https://vercel.com/).

[asozial.dev](http://asozial.dev/)

## Run the application

With all the setup done, you should be able to run the app. In the asozial (outer) folder, run the command npm run dev to start the backend and frontend application. Optionally, you can run the backend in one terminal window and frontend in another. Backend runs in http://localhost:5005

Frontend runs in http://localhost:3000 , going to this URL to test the connection.