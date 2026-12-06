# Webpack

Introduction to Webpack: basic setup, config files, loaders, plugins,
code splitting and the development server.

## Learning objectives

- How to setup Webpack for a basic project
- Entry points, output, and loaders
- How to add plugins
- How to split your code into chunks
- How to setup a dev server

## Requirements

- Ubuntu 20.04 LTS, node 20.x.x, npm 9.x.x

## Tasks

| Task | Directory | Description |
| ---- | --------- | ----------- |
| 0. Basic setup | `task_0` | Webpack with no config file; jQuery adds three paragraphs. Output in `dist/`. Run `npx webpack` (or `npm run build`). |
| 1. Webpack with a config file | `task_1` | `webpack.config.js` in production mode, output `public/bundle.js`. Button click counter debounced with Lodash (500 ms). Run `npm run build`. |
| 2. Adding CSS & Images | `task_2` | `style-loader` / `css-loader` for CSS, `file-loader` + `image-webpack-loader` for optimized images (logo as CSS background). Run `npm run build`. |
| 3. Dev servers, modules, and tree shaking | `task_3` | Three entry points (`header`, `body`, `footer`) built to `[name].bundle.js`, shared jQuery/Lodash chunk via `splitChunks`, `HtmlWebpackPlugin`, `CleanWebpackPlugin`, inline source maps, dev server on port 8564. Run `npm run start-dev` or `npm run build`. |

## Usage

```sh
cd Webpack/task_X
npm install
npm run build
```
