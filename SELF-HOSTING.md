# Run Baileys Gateway on your own infrastructure

Use an authorized checkout of the gateway application. This public repository contains the product documentation.

1. Install a current Node.js runtime and have PostgreSQL and Redis available. For a local container install, install Docker with Compose support.
2. In the application checkout, copy the environment example to a private environment file. Set a unique application key and private credentials for the database, queue and administrator. Configure a mail server for signup, account recovery and invitations. Set the public base address correctly before sending email links.
3. For the container setup, run `npm start` in the application checkout. For an existing PostgreSQL and Redis installation, install dependencies with `npm ci`, build with `npm run build`, then start with `npm run serve` under your process manager.
4. Check `/health` for the running release and `/health/ready` for database and queue readiness. Set up HTTPS before exposing the service.
5. Create an account, link a test number, scope an application key to it, and send to a test recipient before connecting customer workflows.

The gateway stores its linked device state in PostgreSQL. Back up the database and keep its access private. Use the [developer reference](https://ww.innovorix.com/docs) to inspect endpoints and request formats. Find deployment details specific to an installation in its application checkout.
