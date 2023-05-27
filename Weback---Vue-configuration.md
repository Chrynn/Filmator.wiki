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

- install [Webpack encore](https://www.npmjs.com/package/@symfony/webpack-encore)
- it will create `node_modules` folder, add it to `.gitignore` file
> - simpler way to integrate Webpack into your application
```
npm i @symfony/webpack-encore
```

- install [Vue](https://www.npmjs.com/package/vue)
```
npm i vue
```

- install [Vue loader](https://www.npmjs.com/package/vue-loader)
> loader for webpack that allows you to author Vue components in a format called Single-File Components
```
npm i vue-loader
```

- install [Webpack CLI](https://www.npmjs.com/package/webpack-cli)
> - set of commands for webpack
```
npm i webpack-cli
```

## Webpack configuration

`webpack.config.js`
- create Webpack configuration file

```javascript
const Encore = require('@symfony/webpack-encore'); // encore implementation

// if environment is not set - set on what is in environment or simple "dev"
if (!Encore.isRuntimeEnvironmentConfigured()) {
    Encore.configureRuntimeEnvironment(process.env.NODE_ENV || "dev");
}

// compiled files are stored at
Encore
    .disableSingleRuntimeChunk() // webpack has (short) runtime 
    .setOutputPath('./www/build') // development (docker)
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

> For Vue 2
```javascript
import Vue from "vue";
import test from '../app/components/test.vue';

new Vue({
    components: {
        test
    }
}).$mount("#vue-mount");
```
> For Vue 3
```javascript
import {createApp} from 'vue/dist/vue.esm-bundler';
import Test from '../../app/components/test.vue';

document.addEventListener('DOMContentLoaded', (e) => {
    const app = createApp({});

    app.component('test', Test);

    app.mount('#app');
});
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

- start webpack compilation server
```
npx webpack-cli --watch
```



