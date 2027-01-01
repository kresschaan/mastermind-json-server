# Mastermind JSON Server (superseded)

A small [json-server](https://github.com/typicode/json-server) mock used in September 2023, while the [Mastermind website](https://github.com/kresschaan/mastermind-website-project) was being built and had no backend.

**This repository is no longer used.** [mastermind-server](https://github.com/kresschaan/mastermind-server) replaced it, and the website does not call this mock. It is kept only for history.

## Running it

It uses pnpm 8, which matches the lockfile:

```sh
pnpm install --frozen-lockfile
pnpm start
```

The mock listens on port 3000 and serves `/users`, `/menu` and `/classes` from `db.json`. All records are fictional.

json-server allows anyone who can reach it to read and change the data, so do not deploy this with real information.
