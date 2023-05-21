Vue needs Webpack for option of creating `.Vue` files, otherwise you have to write it as string to javascript file

> example

```javascript
Vue.compontent("v-login-form", {
    data: () => ({
        username: "nette",
    }),
    methods: {
        async submit() {
            
        }
    },
    template: `
    <form @submit.prevent="submit">
        <div class="form-group row rb-4">
    `,
});

```

> Signpost
> 1. Node implementation
> 2. Run node
> 3. Configuration

Firstly we need to implement Node technology.

## Node configuration

`.docker/node/Dockerfile`

- create new Docker image (container)

```dockerfile
# Initialize Node (version) for alpine
FROM node:18.0.0-alpine3.14

# Run next commands as root user (the highest rights)
USER root

# Define work directory (main tree)
WORKDIR /
```

`.docker/docker-compose.yml`

- register new Docker image

> ⚠️
> 
> make sure:
> - file paths are correct
> - ports are not reserved yet

```yml
node:
container_name: Node
build:
  context: ./..
  dockerfile: ./.docker/node/Dockerfile
working_dir: /srv
volumes:
  - ./../:/srv:delegated
ports:
  - "8080:8080"
  - "8888:8888"
command: [ "tail", "-f", "/dev/null" ]
```
`Makefile`
- add new commands

```makefile
# join Node container
exec\:node:
	docker-compose -f .docker/docker-compose.yml exec node sh;
	
# install defined packages from package.json file
setup:
	docker-compose -f .docker/docker-compose.yml exec node npm install;
```
- rebuild Docker images
```
make up:build
```

Now we can use Node in our project
> ⚠️
> 
> Docker is virtual server for development 
> - on production is not used Dockerfile but terminal
> - `RUN` in Dockerfile is alias for calling a command

### Run Node

- use new command to join Docker container
```
make exec:node
```

- initialize project to Node
- it will create `package.json` & `package-lock.json` files
- you can keep default stats for `package.json` (enter all)
- also you can add `package-lock.json` into `.gitignore`
```
npm init
```

- install [yarn](https://yarnpkg.com/getting-started)
- check if has been installed properly with `yarn --version` or simple `yarn -v`
```
npm install --global yarn --force
```

- if you do not have latest node version - update it asap (as soon as possible)
```
npm install -g npm@9.6.1
```

- install [Webpack encore](https://symfony.com/doc/current/frontend.html) & [Vue](https://vuejs.org/) + loader, template compiler, babel
```
yarn add @symfony/webpack-encore vue vue-loader vue-template-compiler @vue/babel-preset-app
```
> - [webpack-encore](https://www.npmjs.com/package/@symfony/webpack-encore) - simpler way to integrate Webpack into your application
> - [vue](https://www.npmjs.com/package/vue) - vue
> - [vue-loader](https://vue-loader.vuejs.org/#what-is-vue-loader) - loader for webpack that allows you to author Vue components in a format called Single-File Components
> - [babel-preset-app](https://www.npmjs.com/package/@vue/babel-preset-app) - default Babel preset used in all Vue CLI projects

- install [Webpack CLI](https://www.npmjs.com/package/webpack-cli) (set of commands for webpack)
```
yarn add webpack-cli --dev
```
- if webapck has not wanted version, update
```
npm update webpack
```

## Webpack configuration

`webpack.config.js`
- create Webpack configuration file

> Encore - just simpler webpack configuration

```javascript
const Encore = require('@symfony/webpack-encore'); // encore implementation

// if environment is not set - set on what is in environment or simple "dev"
if (!Encore.isRuntimeEnvironmentConfigured()) {
    Encore.configureRuntimeEnvironment(process.env.NODE_ENV || "dev");
}

// compiled files are stored at
Encore
    .disableSingleRuntimeChunk() // webpack has (short) runtime 
    .setOutputPath('../public/build') // development (docker)
    .setPublicPath('/build') // production (server)
    .addEntry('main', './www/main.js') // Vue initialization file
    .enableVueLoader(() => {}, { runtimeCompilerBuild: true }) // enable v-loader
    .cleanupOutputBeforeBuild() // old files are cleaned (turn it off if you need them)
    .enableSourceMaps(Encore.isDev()); // enable source maps (for development mode)

module.exports = Encore.getWebpackConfig();
```

## Vue configuration

`www/main.js`
- create Vue configuration file

```javascript
import Vue from "vue";

new Vue({}).$mount("#vue-mount");
```

`@layout.latte`
- initialize (mount) Vue into main template by Vue wrap
- use wrap over all or for single scope

```latte
<body>
    <div id="vue-mount">
        {** content **}
    </div>
</body>
```

- call command to run created config files
- it will create compiled files to defined folder

```
npx webpack-cli
```


