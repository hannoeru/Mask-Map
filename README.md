# 口罩即時查 Mask Map (Taiwan)

![口罩即時查](https://raw.githubusercontent.com/hannoeru/Mask-Map/master/doce/img/screenshot.png)

## Data from

https://raw.githubusercontent.com/kiang/pharmacies/master/json/points.json

## Build

### Project setup

```
npm install
```

#### Compiles and hot-reloads for development

```
npm run serve
```

#### Compiles and minifies for production

```
npm run build
```

#### Lints and fixes files

```
npm run lint
```

## Deploy

The site is a Cloudflare Worker with static assets, set up in `cloudflare.config.ts`. Workers Builds deploys it from `master` with the `cf` CLI.

To check a deploy without uploading:

```
npx cf deploy --dry-run
```

To deploy a preview of the current branch, or to deploy to production:

```
npm run deploy:preview
npm run deploy
```
