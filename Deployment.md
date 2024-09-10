
# Next.js Installation

First, follow the [Next.js Offical Installation Guide](https://nextjs.org/docs/getting-started/installation) to install Next.js for this project.

# Static Export

Since no Next.js Serverside Only feature is used, this project could be deployed using **Static Export** feature.

To generate the production files, run:

```shell
next build
```

or

```shell
npm run build
```

Which would generate static files at `/out` directory.

> For more info about Static Export, please check out [Next.js Offical Docs](https://nextjs.org/docs/app/building-your-application/deploying/static-exports)

# Running Using Local Server

If you successfully finished the first step, you should have Node.js env on your computer.

To host a local server, you could use `http-server` as follow:

```shell
npx http-server ./out -o -p 9999
```

Running the script above at the root directory of the project 
will set up an local server using `/out` directory, and the website will be available at:
http://localhost:3000/simulate/

# Github Pages

[![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/nfsandbox/time_slice_allo_visualize/nextjs.yml?style=for-the-badge&logo=next.js&label=Github%20Page%20Deployment)](https://github.com/NFSandbox/time_slice_allo_visualize/actions/workflows/nextjs.yml)

This project has configured Github Actions for auto deployment to Github Pages.


The Github Action script will automatically generate the static files and deploy it to the [Github Pages of this project](https://nfsandbox.github.io/time_slice_allo_visualize/).

> - For script detail, check out [Auto-deployment Workflow Config of this project](https://github.com/NFSandbox/time_slice_allo_visualize/blob/main/.github/workflows/nextjs.yml)
> - For more info about Github Pages, check out: https://pages.github.com/